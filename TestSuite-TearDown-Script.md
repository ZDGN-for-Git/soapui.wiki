Script Groovy issu du projet SoapUI de Démo

```java
/*
*Licensed under the Apache License, Version 2.0 (the "License");
*you may not use this file except in compliance with the License.
*You may obtain a copy of the License at
*
*    http://www.apache.org/licenses/LICENSE-2.0

*Unless required by applicable law or agreed to in writing, software
*distributed under the License is distributed on an "AS IS" BASIS,
*WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
*See the License for the specific language governing permissions and
*limitations under the License.
*/

import com.fasterxml.jackson.databind.*
import com.fasterxml.jackson.databind.JsonNode
import com.fasterxml.jackson.databind.node.ArrayNode
import com.eviware.soapui.model.testsuite.TestRunner.*
import com.eviware.soapui.model.testsuite.TestCaseRunner
import com.eviware.soapui.model.testsuite.TestStepResult

import java.io.BufferedWriter

import java.nio.charset.StandardCharsets
import java.nio.file.Files
import java.nio.file.Path
import java.nio.file.Paths

import java.time.LocalDateTime
import java.time.format.DateTimeFormatter

/**
* <h1>Script de génération des fichiers Allure pour création d'un rapport</h1>
*
* <p>En l'état ce script a pour fonction de rejouer les exécutions des TestCase en échec au sein d'une TestSuite,
* et de produire les fichiers json qui serviront à la création du rapport Allure.</p>
*
* <p>Il doit être copié dans la partie <b>Teardown Script</b> d'une ou plusieurs TestSuites.
* A minima, la TestSuite doit posséder les <b>Custom Properties</b> suivantes:
* <ul>
* <li>RerunCount: valeur numérique du nombre de rejeu en cas d'échec</li>
* <li>feature*: la feature ou le thème associé à la TestSuite</li>
* <li>severity*: la sévérité de la TestSuite (doit faire partie de la liste suivante: "blocker", "critical", "normal", "minor","trivial")</li>
* </ul>
*
* *<i>Ces deux propriétés peuvent être surchargées au niveau du TestCase pour plus de détail.</i></p>
*
* @author David Guyon
* @version 1.0
* @since: octobre 2020
*
*/


/* Déclaration des variables générales */
ObjectMapper mapper = new ObjectMapper()			// Instance du mapper JSON de Jackson
String projectName = runner.getTestSuite().getProject().name			// Nom du projet SoapUI
String testSuiteName = runner.getTestSuite().name			// Nom de la suite de test SoapUI
String rerunPropertyValue = testSuite.getPropertyValue("RerunCount")			// Valeur de la propriété dédiée au rejeu
Integer reRunCount		// Nombre de rejeu en cas d'échec

if (rerunPropertyValue == null) {
	reRunCount = 0
} else {
	reRunCount = Integer.parseInt(rerunPropertyValue)
}
Boolean failTestSuite = false			// Booléen du statut d'échec de la suite de test

/* Création du fichier des données d'exécution */
createExecutorFile(projectName)

/* Boucle sur les résultats des TestCases */
for ( testCaseResult in runner.results ) {

	/* Variables générales du TestCase */
	String testCaseUUID = UUID.randomUUID().toString()			// Identifiant unique du TesCase
	String testCaseName = testCaseResult.getTestCase().name			// Nom du TestCase
	String testCaseDescription = testCaseResult.getTestCase().description			// Description du TestCase
	String testCaseStatus = getAllureTestCaseStatus(testCaseResult.getStatus().toString())			// Statut du TestCase au format Allure
	Long testCaseStopTimeStamp = testCaseResult.getStartTime() + testCaseResult.getTimeTaken()			// Calcul du TimeStamp de fin d'exécution du TestCase
	JsonNode testCaseNode = mapper.createObjectNode()			// Noeud JSON du TestCase

	/* Informations du TestCase */
	testCaseNode.put("fullName", projectName + " - " + testSuiteName + " - " +  testCaseName)
	testCaseNode.put("name", testCaseName)
	testCaseNode.put("stage", runner.getStatus().toString())
	testCaseNode.put("description", testCaseDescription)
	testCaseNode.put("status", testCaseStatus)
	testCaseNode.put("uuid", testCaseUUID)
	testCaseNode.put("start", testCaseResult.getStartTime())
	testCaseNode.put("stop", testCaseStopTimeStamp)

	/* Labels	*/
	labelArrayNode = mapper.createArrayNode()
	labelArrayNode.add(createLabelNode(mapper, "suite", testSuiteName))
	labelArrayNode.add(createLabelNode(mapper, "story", testSuiteName))
	labelArrayNode.add(createLabelNode(mapper, "feature", getFeature(testCaseResult)))
	labelArrayNode.add(createLabelNode(mapper, "epic", "Functional Tests"))
	labelArrayNode.add(createLabelNode(mapper, "severity", getSeverity(testCaseResult)))
	testCaseNode.put("labels", labelArrayNode)

	/* Paramètres */
	testCaseNode.put("parameters", createParametersArrayNode(mapper, testCaseResult))

	// Gestion failure
	ArrayNode testStepsArrayNode = mapper.createArrayNode()
	Boolean failureFlag = false
	String testCaseStatusMessage = ""
	String testCaseStatusTrace = ""

    	// Si le cas de test est en échec
    /*
    * Dans SoapUI les statuts sont FINISHED ou FAILED
    * Dans ReadyAPI, les statuts sont PASS ou FAIL
    */
    if ( testCaseResult.getStatus().toString() == 'FAIL' || testCaseResult.getStatus().toString() == 'FAILED' ) {

		/* TODO: Implémenter le retry avec sauvegarde des tentatives dans le rapport */
		ArrayNode testCaseRetriesNode = mapper.createArrayNode()

		/*
		* Boucle de rejeu des TestCases en échec
		*/
		if (reRunCount != 0) {
			TestCaseRunner tRunner
			for (i = 0; i < reRunCount; i++) {
				tRunner = testCaseResult.testCase.run(null, false)
				log.info("Nouvelle tentative... " + testCaseName + " (" + (i + 1) + "/" + reRunCount + ")")
				//
				/* TODO: Identifier le résultat de l'exécution précendente */
				testCaseRetriesNode.add(createRetryNode(mapper, tRunner.getResults().get(0)))
				//
				if(tRunner.getStatus().toString() == "PASS") {
						runner.status = Status.FINISHED //Change test suite status to PASS
						break;
				}
			}
			testCaseNode.put("retries", testCaseRetriesNode)
		}

		JsonNode testCaseStatusDetailsNode = mapper.createObjectNode()
		testCaseStatusDetailsNode.put("message", testCaseStatusMessage)
		testCaseStatusDetailsNode.put("trace", testCaseStatusTrace)
		testCaseNode.put("statusDetails", testCaseStatusDetailsNode)

	}

	/* Boucle sur les résultats des TestSteps */
	for ( testStepResult in testCaseResult.getResults() ) {
		testStepsArrayNode.add(createTestStepNode(mapper, testStepResult))
	}

	testCaseNode.put("steps", testStepsArrayNode)

	// Ecriture des fichiers de résultat Allure
	writeResultToFile(testCaseUUID, mapper.writerWithDefaultPrettyPrinter().writeValueAsString(testCaseNode))

}

// Ecriture des fichiers annexe
createEnvironmentPropertiesFile()
createCategoriesFile()

// ###################################
// ##						PROCEDURES					##
// ###################################

/*
* Récupération du statut du TestCase au format Allure
*/
private String getAllureTestCaseStatus(String status) {
	LinkedHashMap allureTestCaseStatusMap = [FAILED: "failed", CANCELED: "broken", FINISHED: "passed"]			// Table d'association des statuts de TestSuite SoapUI et Allure (maque les statuts SoapUI INITIALIZED, RUNNING et WARNING)
	return allureTestCaseStatusMap[status]
}

/*
* Récupération du statut du TestStep au format Allure
*/
private String getAllureTestStepStatus(String status) {
	LinkedHashMap allureTestStepStatusMap = [FAILED: "failed", CANCELED: "broken", OK: "passed", UNKNOWN: "unknown"]			// Table d'association des statuts de TestCase SoapUI et Allure (maque le statut Allure SKIPPED
	return allureTestStepStatusMap[status]
}

/*
* SEVERITY
*
* Liste des sévérités: BLOCKER("blocker"), CRITICAL("critical"), NORMAL("normal"), MINOR("minor"), TRIVIAL("trivial")
*
*/
private String getSeverity(TestCaseRunner result) {
	String severity = "trivial"
	if ( result.getTestCase().getPropertyValue("severity") != null ) {
		severity = result.getTestCase().getPropertyValue("severity")
	} else if ( result.getTestCase().getTestSuite().getPropertyValue("severity") != null ) {
		severity = result.getTestCase().getTestSuite().getPropertyValue("severity")
	}
	return severity
}

/*
* FEATURE
*
* TODO: gestion de plusieurs features
* Avec par exemple:
* List<String> featuresList = testCaseResult.getTestCase().getPropertyValue("feature").split(",").trim()
* Puis ajouter des labelFeatureNode pour chaque entrée de la liste
* (à confirmer que ce ne soit pas une liste [] à passer dans la valeur)
*
*/
private String getFeature(TestCaseRunner result) {
	String feature = ""
	if ( result.getTestCase().getPropertyValue("feature") != null ) {
		feature = result.getTestCase().getPropertyValue("feature")
	} else if (result.getTestCase().getTestSuite().getPropertyValue("feature") != null ) {
		feature = result.getTestCase().getTestSuite().getPropertyValue("feature")
	}
	return feature
}

/*
* Création d'un JsonNode pour la partie <b>labels</b> du TestCase
*
* Liste des labels disponibles: OWNER("owner"), SEVERITY("severity"), ISSUE("issue"), TAG("tag"), TEST_TYPE("testType"), PARENT_SUITE("parentSuite")
* SUITE("suite"),* SUB_SUITE("subSuite"), PACKAGE("package"), EPIC("epic"), FEATURE("feature"), STORY("story"), TEST_CLASS("testClass"), TEST_METHOD("testMethod")
* HOST("host"), THREAD("thread"), LANGUAGE("language"), FRAMEWORK("framework"), RESULT_FORMAT("resultFormat")
*
*/
private JsonNode createLabelNode(ObjectMapper mapper, String name, String value) {
	JsonNode labelNode = mapper.createObjectNode()
	labelNode.put("name", name)
	labelNode.put("value", value)
	return labelNode
}

/*
* Création d'un ArrayNode pour la partie <b>parameters</b> du TestCase
*/
private ArrayNode createParametersArrayNode(ObjectMapper mapper, TestCaseRunner result) {
	ArrayNode testCaseParametersNode = mapper.createArrayNode()
	for ( testCaseProperty in result.getTestCase().getPropertyList() ) {
		String propertyValue = testCaseProperty.getValue().toString()
		if ( propertyValue != "feature" && propertyValue != "severity") {
			testCaseParameterNode = mapper.createObjectNode()
			testCaseParameterNode.put("name", testCaseProperty.getName())
			testCaseParameterNode.put("value", propertyValue)
			testCaseParametersNode.add(testCaseParameterNode)
		}
	}
	return testCaseParametersNode
}

/*
* Création d'un JsonNode pour la partie <b>retries></b> du TestCase
*/
private JsonNode createRetryNode(ObjectMapper mapper, TestStepResult result) {
	JsonNode retryNode = mapper.createObjectNode()
	retryNode.put("uid", UUID.randomUUID().toString())
	retryNode.put("status", getAllureTestStepStatus(result.getStatus().toString()))
	retryNode.put("statusDetails", result.messages)
	retryNode.put("time", result.getTimeStamp())
	return retryNode
}

/*
* Création d'un JsonNode pour un TestStep
*/
private JsonNode createTestStepNode(ObjectMapper mapper, TestStepResult result) {
	String testStepName =  result.getTestStep().name
	String testStepDescription = result.getTestStep().description
	String testStepStatus = getAllureTestStepStatus(result.getStatus().toString())
	Long testStepStopTimeStamp = result.getTimeStamp() + result.getTimeTaken()

	JsonNode testStepNode = mapper.createObjectNode()
	testStepNode.put("name", testStepName)
	testStepNode.put("description", testStepDescription)
	testStepNode.put("status", testStepStatus)
	testStepNode.put("start", result.getTimeStamp())
	testStepNode.put("stop", testStepStopTimeStamp)

	// En cas d'échec
	if ( testStepStatus == "failed" ) {
		// TestStep
		String message = ""
		result.messages.each() { msg -> message = msg + "\n" }
		//
		JsonNode testStepStatusDetailsNode = mapper.createObjectNode()
		// Par défaut on place les valeurs à false
		testStepStatusDetailsNode.put("known", false)
		testStepStatusDetailsNode.put("muted", false)
		testStepStatusDetailsNode.put("flaky", false)
		testStepStatusDetailsNode.put("message", "Détails")
		if ( result.getError() != null ) {
			testStepStatusDetailsNode.put("trace", result.getError().toString())
		} else {
			testStepStatusDetailsNode.put("trace", message)
		}
		testStepNode.put("statusDetails", testStepStatusDetailsNode)
		// TestCase
		failureFlag = true
		String testCaseStatusMessage = result.messages[0]
		if ( result.messages.size() > 1 ) {
			testCaseStatusTrace = message
		} else {
			testCaseStatusTrace = result.messages[0]
		}
	}
	return testStepNode
}

/**
* Mapping des statuts SoapUI avec ceux d'Allure
* --> Prendre en compte les statuts des deux versions de SoapUI (Freeware et Pro)
*
* SOAPUI:
* [Java] Enum TestRunner.Status CANCELED, FAILED, FINISHED, INITIALIZED, RUNNING, WARNING
* [Java] Enum TestStepResult.TestStepStatus CANCELED, FAILED, OK, UNKNOWN
* READY API:
* [Java] Enum TestStepStatus CANCELED, FAILED, OK, UNKNOWN
*
* ALLURE: FAILED("failed"), BROKEN("broken"), PASSED("passed"), SKIPPED("skipped"), UNKNOWN("unknown")
*
*/
def getAllureStatus(String status) {
	switch(status) {
		case "OK":
			return "passed"
			break
		case "FAILED":
			return "failed"
			break
		case "CANCELED":
			return "skipped"
			break
		case "UNKNOWN":
			return "unknown"
			break
		default:
			return "unknown"
			break
	}
}

/*
* Génération d'un fichier de résultat
*/
def writeResultToFile(String testCaseUUID, String valueAsString) {
	log.info "-------------------------------------------------------------------------------------------------"
	log.info "Writing result to file ${testCaseUUID}-result.json"
    Path path = Paths.get(context.expand('${projectDir}') + "/Project Démo Groovy/allure results/${testCaseUUID}-result.json")
    BufferedWriter writer = Files.newBufferedWriter(path, StandardCharsets.UTF_8)
    writer.append(valueAsString)
    writer.flush()
}

/*
* Génération du fichier de l'environment
*/
def createEnvironmentPropertiesFile() {

	String header = LocalDateTime.now().format(DateTimeFormatter.ofPattern("E dd LLLL yyyy HH:mm:ss"))
	String osName = System.getProperty("os.name")
	String osVersion = System.getProperty("os.version")
	String osArchitecture = System.getProperty("os.arch")
	String soapuiHome = System.getProperty("soapui.home")
	String soapuiExtLibraries = System.getProperty("soapui.ext.libraries")
	String userName = System.getProperty("user.name")
	String userDir = System.getProperty("user.dir")
	String javaLibraryPath = System.getProperty("java.library.path")
	String javaVendor = System.getProperty("java.vendor")
	String javaIOTempDir = System.getProperty("java.io.tmpdir")
	String javaHome = System.getProperty("java.home")
	String javaVersion = System.getProperty("java.version")
	String javaVersionDate = System.getProperty("java.version.date")
	String javaRuntimeName = System.getProperty("java.runtime.name")
	String javaRuntimeVersion = System.getProperty("java.runtime.version")
	String javaVmName = System.getProperty("java.vm.name")
	String javaVmInfo = System.getProperty("java.vm.info")
	String javaVmVersion = System.getProperty("java.vm.version")
	String javaVmSpecification = System.getProperty("java.vm.specification.vendor")

	String properties = """#${header}
		os.name=${osName}
		os.version=${osVersion}
		os.arch=${osArchitecture}
		soapui.home=${soapuiHome}
		soapui.ext.libraries=${soapuiExtLibraries}
		user.name=${userName}
		user.dir=${userDir}
		java.library.path=${javaLibraryPath}
		java.vendor=${javaVendor}
		java.io.tmpdir=${javaIOTempDir}
		java.home=${javaHome}
		java.version=${javaVersion}
		java.version.date=${javaVersionDate}
		java.runtime.name=${javaRuntimeName}
		java.runtime.version=${javaRuntimeVersion}
		java.vm.name=${javaVmName}
		java.vm.info=${javaVmInfo}
		java.vm.version=${javaVmVersion}
		java.vm.specification.vendor=${javaVmSpecification}"""

	Path path = Paths.get(context.expand('${projectDir}') + "/Project Démo Groovy/allure results/environment.properties")
	if ( !Files.exists(path) ) {
		BufferedWriter writer = Files.newBufferedWriter(path, StandardCharsets.UTF_8)
		writer.append(properties)
		writer.flush()
	}

}

/**
* Génération du fichier des catégories personnalisées
*
* La bonne pratique est de garder le nom générique du type d'assertion pour avoir une correspondance
*
* https://www.soapui.org/docs/functional-testing/validating-messages/getting-started-with-assertions/
*
* Property Content Category
* -------------------------
* Contains: Searches for the existence of a string token in the property value, supports regular expressions. Applicable for any property.
* Message Content Assertion: Allows for complex content validation of XML messages. Applicable to any property containing XML.
* Not Contains: Searches for the non-existence of a string token in the property value, supports regular expressions. Applicable to any property.
* XPath Match: uses an XPath expression to select content from the target property and compares the result to an expected value. Applicable to any property containing XML.
* XQuery Math: uses an XQuery expression to select content from the target property and compares the result to an expected value. Applicable to any property containing XML.
*
* Compliance, Status and Standards
* --------------------------------
* HTTP Download all resource: downloads all resources referred to be an HTML document (images, scripts, etc.) and validates that they are all available. Applicable to any property containing HTML.
* Invalid HTTP Status Codes: checks that the target TestStep received an HTTP result with a status code not in the list of defined codes. Applicable to any TestStep that receives HTTP messages
* Not SOAP Fault: validates that the last received message is not a SOAP Fault. Applicable to SOAP TestSteps.
* Schema Compliance: validates that the last received message is compliant with the associated WSDL or WADL schema definition. Applicable to SOAP and REST TestSteps. The schema definition URL supports Property Expansions (e.g. ${#System#my.wsdl.endpoint}/services/PortType?wsdl ).
* SOAP Fault: validates that the last received message is a SOAP Fault. Applicable to SOAP TestSteps SOAP Request - validates that the last received request is a valid SOAP Request. Applicable to MockResponse TestSteps only.
* SOAP Response: validates that the last received response is a valid SOAP Response. Applicable to SOAP TestRequest Steps only.
* Valid HTTP Status Codes: checks that the target TestStep received an HTTP result with a status code in the list of defined codes. Applicable to any TestStep that receives HTTP messages.
* WS-Addressing Request: validates that the last received request contains valid WS-Addressing Headers. Applicable to MockResponse TestSteps only.
* WS-Addressing Response: validates that the last received response contains valid WS-Addressing Headers. Applicable to SOAP TestRequest Steps only.
* WS-Security Status: validates that the last received message contained valid WS-Security headers. Applicable to SOAP TestSteps.
*
* Script
* ------
* Script Assertion: runs a custom script to perform arbitrary validations. Applicable to TestSteps only (i.e. not properties).
*
* SLA
* ---
* Response SLA: validates that the last received response time was within the defined limit. Applicable to Script TestSteps and TestSteps that send requests and receive responses.
*
* JMS
* ---
* JMS Status: validates that the JMS request of the target TestStep executed successfully. Applicable to Request TestSteps with a JMS endpoint.
* JMS Timeout: validates that the JMS statement of the target TestStep did not take longer than the specified duration. Applicable to Request TestSteps with a JMS endpoint.
*
* JDBC
* ----
* JDBC Status: validates that the JDBC statement of the target TestStep executed successfully. Applicable to JDBC TestSteps only.
* JDBC Timeout: validates that the JDBC statement of the target TestStep did not take longer than the specified duration. Applicable to JDBC TestSteps only.
*
* Security
* --------
* Sensitive Information Exposure: Checks that the last received message does not expose an sensitive information about the target system. Applicable to REST, SOAP and HTTP TestSteps.
*
*
* Property Content Assertions
* ---------------------------
* https://support.smartbear.com/readyapi/docs/testing/assertions/reference/property/index.html
*
* Contains Assertion: The Contains assertion searches for specified text in a request or response.
* Equals Assertion: The Equals assertion checks whether the property value equals to some other value.
* Equals Binary Assertion: The Equals Binary assertion checks the binary identity of the response and some other response or file.
* Not Contains Assertion: The Not Contains assertion searches for absent string tokens.
* Message Content Assertion: The Message Content assertion checks the content of messages and properties according to complex rules.
*
* JSONPath Count Assertion: The JSONPath Count assertion uses a JSONPath expression to count the occurrences of an element in the request or response.
* JSONPath Existence Match Assertion: The JSONPath Existence Match assertion uses a JSONPath expression to select content from the target property and check whether it exists.
* JSONPath RegEx Match Assertion: The JSONPath RegEx Match assertion uses a JSONPath expression to select content from the target property and compare the result to a regular expression you have specified.
* JSONPath Match Assertion: The JSONPath Match assertion uses a JSONPath expression to select content from the target property and compare the result to the value you expect.
*
* XPath Match Assertion: The XPath Match assertion uses an XPath expression to select content from the target request or response node and compare it to the value you expect.
*
* XQuery Match Assertion: The XQuery Match assertion uses an XQuery expression to select content from the target property and compare the result to the value you expect.
*
* Compliance Assertions
* ---------------------
* https://support.smartbear.com/readyapi/docs/testing/assertions/reference/compliance/index.html
*
* Script Assertion
* ----------------
* https://support.smartbear.com/readyapi/docs/testing/assertions/reference/script.html
*
*/
def createCategoriesFile() {

	String customCategories = """[
		{
		"name": "Assertion Error",
		"description": "Error Thrown by Generic Assertion",
		"descriptionHtml": "Error Thrown by Generic Assertion",
		"messageRegex": ".*Assertion failed.*",
		"traceRegex": ".*Assertion failed.*",
		"matchedStatuses": ["failed"],
		"flaky": false
		},
		{
		"name": "Script Assertion Error",
		"description": "Error Thrown by Script Assertion",
		"descriptionHtml": "Error Thrown by Script Assertion",
		"messageRegex": ".*Script Assertion.*",
		"traceRegex": ".*Script Assertion.*",
		"matchedStatuses": ["failed"],
		"flaky": false
		},
		{
		"name": "Connection Error",
		"description": "Error Thrown by Connection",
		"descriptionHtml": "Error Thrown by Connection",
		"messageRegex": ".*HttpHostConnectException.*",
		"traceRegex": ".*HttpHostConnectException.*",
		"matchedStatuses": ["failed"],
		"flaky": false
		},
		{
		"name": "Comparison Error",
		"description": "Error Thrown by Generic Comparison Assertion",
		"descriptionHtml": "Error Thrown by Generic Comparison Assertion",
		"messageRegex": ".*Comparison failed.*",
		"traceRegex": ".*Comparison failed.*",
		"matchedStatuses": ["failed"],
		"flaky": false
		},
		{
		"name": "Contains Error",
		"description": "Error Thrown by Contains Assertion",
		"descriptionHtml": "Error Thrown by Contains Assertion",
		"messageRegex": ".*Contains.*.*",
		"traceRegex": ".*Contains.*.*",
		"matchedStatuses": ["failed"],
		"flaky": false
		},
		{
		"name": "HTTP Status Code Error",
		"description": "Error Thrown by HTTP Status Code Assertion",
		"descriptionHtml": "Error Thrown by HTTP Status Code Assertion",
		"messageRegex": ".*Valid HTTP Status Codes.*",
		"traceRegex": ".*Valid HTTP Status Codes.*",
		"matchedStatuses": ["failed"],
		"flaky": false
		},
		{
		"name": "JsonPath Existence Error",
		"description": "Error Thrown by JsonPath Match Assertion",
		"descriptionHtml": "Error Thrown by JsonPath Match Assertion",
		"messageRegex": ".*JsonPath Existence Match.*.*",
		"traceRegex": ".*JsonPath Existence Match.*",
		"matchedStatuses": ["failed"],
		"flaky": false
		},
		{
		"name": "Match Content Error",
		"description": "Error Thrown by Match Content Assertion",
		"descriptionHtml": "Error Thrown by Match Content Assertion",
		"messageRegex": ".*Match Content.*.*",
		"traceRegex": ".*Match Content.*",
		"matchedStatuses": ["failed"],
		"flaky": false
		}
		]"""

	Path path = Paths.get(context.expand('${projectDir}') + "/Project Démo Groovy/allure results/categories.json")
	if ( !Files.exists(path) ) {
		BufferedWriter writer = Files.newBufferedWriter(path, StandardCharsets.UTF_8)
		writer.append(customCategories)
		writer.flush()
	}
}

/*
* Génération du fichier des informations de l'exécuteur
*/
def createExecutorFile(String projectName) {

	String buildName = LocalDateTime.now().format(DateTimeFormatter.ofPattern("ddMMyyyyHHmm"))
	String reportUrl =  context.expand('${projectDir}') + "\\Project Démo Groovy\\allure report\\index.htm"

	String executor = """{
	"name": "SoapUI",
	"type": "",
	"url": "http://example.org",
	"buildOrder": 13,
	"buildName": "${buildName}",
	"buildUrl": "http://example.org/build#",
	"reportUrl": "${reportUrl}",
	"reportName": "${projectName}"
}"""

	Path path = Paths.get(context.expand('${projectDir}') + "/Project Démo Groovy/allure results/executor.json")
	if ( !Files.exists(path) ) {
		BufferedWriter writer = Files.newBufferedWriter(path, StandardCharsets.UTF_8)
		writer.append(executor)
		writer.flush()
	}
```