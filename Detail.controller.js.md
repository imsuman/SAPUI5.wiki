/* global Map, Set */
sap.ui.define([
	"startv2appli/controller/BaseController",
	"sap/ui/model/json/JSONModel",
	"sap/m/MessageBox",
	"startv2appli/util/Utils",
	"startv2appli/util/STARTTRKorrPicker",
	"sap/m/TablePersoController",
	"sap/m/MessageToast",
	"sap/ui/model/ValidateException",
	"sap/ui/model/SimpleType",
	"startv2appli/util/STARTAssistant"
], function (BaseController, JSONModel, MessageBox, Utils, STARTTRKorrPicker, TablePersoController, MessageToast, ValidateException,
	SimpleType, STARTAssistant) {
	"use strict";

	var _isBelow;
	var _actionTableValueFieldPath;
	var auditLogURL;
	var analyticsURL;
	var sCustomCodeMode;
	var iCustomCodeInsertionStep = -1;
	var selectedTimePeriodForAnalytics = "last10";
	var selectedUserForAnalytics = "allUsers";
	var that;
	var versionflag = true;
	var timeFilter = null;
	var userFilter = null;
	var logurl;
	var logurl_additional;
	var sSystemData;
	var sTargetSystem;
	var sUserTarget;
	var sTestcaseDescription;
	var sTestcaseUrlEdit;
	var createdsoftcomp;
	var createdrelease;
	var isVersionOrCopy;
	var isLATSettingsOn = false;
	var isPerfSettingsOn = false;
	var executionMode = "functional";
	// sMode: copy/edit/copy_version
	var sMode = ""; // used to distinguish during Locking of Transport Req

	return BaseController.extend("startv2appli.controller.Detail", {
		utils: Utils,
		oLastLogModel: undefined,
		oView: undefined,
		oIconTabBar: undefined,
		oTestcaseData: undefined,
		sTestcaseName: undefined,
		sTestcaseVersion: undefined,
		oTestcaseDetailsModel: undefined,
		oCustomCodeModel: undefined,
		oCustomCodeEditModel: undefined,
		oCustomCodeSearchModel: undefined,
		oCustomCodeSearchFilterModel: undefined,
		aCustomCodeArray: [],
		aCustomCodeEditArray: [],
		mCustomCodeMap: new Map(),
		mCustomCodeEditMap: new Map(),
		assistant: STARTAssistant,

		onInit: function () {
			this.resourceBundle = this.getResourceBundle();
			that = this;
			this.renderAnalytics();
			var oViewActivityTable;
			var oEditActivityTable;
			var oActivityModel, oActivityModelEdit;
			try {
				if (!this.oViewModel) {
					this.oViewModel = this.getViewModel();
				}
				if (!this.oEventBus) {
					this.oEventBus = this.getEventBus();
				}
				this.oTestcaseDetailsModel = new JSONModel({
					testcaseName: "",
					testcaseVersion: "",
					testcaseDescription: "",
					browser: "",
					isHeadlessMode: false,
					uiTech: "",
					systemData: "",
					execSystemData: "",
					targetSystem: "",
					execTargetSystem: "",
					variantXml: "",
					copyToName: "",
					softwareComponent: "",
					release: "",
					sPackage: "$TMP",
					userTarget: "",
					testCopyDescription: "",
					softwareComponentCopy: "",
					releaseCopy: "",
					SpLevelCopy: "",
					testcaseVersionCopy: "",
					sPackageCopy: "$TMP",
					testdatavar: "",
					isLATExecutionMode: false,
					isPerfExecutionMode: false,
					appName: "",
					appComponent: "",
					gtpTestPlan: "",
					translationSystem: "",
					testSys: "",
					isLATSettingsEnabled: false,
					validLanguageDetails: false,
					isPerfSettingsEnabled: false,
					validPerfDetails: false,
					selectedLanguages: [],
					debugSteps: ""

				});

				this.versionModel = new JSONModel({
					TransportPkg: "",
					TransportReq: "",
					TestCaseName: "",
					TestCaseDescription: "",
					Sdc: "",
					Rfc: "",
					Version: "",
					SoftwareComp: "",
					ReleaseId: ""
				});

				this.oCustomCodeOptionsModel = new JSONModel({
					"create": false,
					"copy": false,
					"reuse": false
				});
				this.oCustomCodeHelpModel = this.getOwnerComponent().getModel("customCodeHelpModel");
				this.oCustomCodeHelpModel.attachRequestCompleted(function (oLoadComplete) {
					that.oCustomCodeHelpModel.refresh(true);
				});

				this.oMoveStepModel = new JSONModel({
					value: "",
					state: "None"
				});
				this.oCustomCodeEditModel = this.getOwnerComponent().getModel("customCodeEditModel");
				this.oCustomCodeEditModel.attachRequestCompleted(function (oRequest) {
					if (that.Utils.isBase64Encoded(that.oCustomCodeEditModel.getProperty("/code"))) {
						that.oCustomCodeEditModel.setProperty("/code", atob(that.oCustomCodeEditModel.getProperty("/code")));
					}
					that.oCustomCodeEditModel.refresh(true);
				});
				this.oCustomCodeSearchModel = new JSONModel();
				this.oCustomCodeSearchFilterModel = new JSONModel({
					busy: false,
					selectedKey: "testcaseDetails",
					testcaseName: "",
					testcaseNameState: "None",
					testcaseNameStateText: "",
					testcaseVersion: "",
					testcaseVersionState: "None",
					testcaseVersionStateText: "",
					customCodeDescription: ""
				});
				this.getView().setModel(this.oViewModel, "detailView");
				sap.ui.getCore().setModel(this.oViewModel, "detailViewModel");
				this.oView = this.getView();
				this.oDetailPage = this.oView.byId("detailPage");
				this.oIconTabBar = this.oView.byId("scriptDetails");
				this.getRouter().getRoute("detail").attachPatternMatched(this._onRouteMatched, this);
				oViewActivityTable = this.getView().byId("activityListViewTable");
				oViewActivityTable.setModel(this.oViewModel, "detailView");
				oEditActivityTable = this.getView().byId("activityListEditTable");
				oEditActivityTable.setModel(this.oViewModel, "detailView");
				this.oViewTable = oViewActivityTable;
				if (this.oViewTable) {
					oActivityModel = new JSONModel({
						activity: []
					});
					this.oViewTable.setModel(oActivityModel, "activityListModel");
				}
				this.oEditTable = oEditActivityTable;
				if (this.oEditTable) {
					oActivityModelEdit = new JSONModel({
						activity: []
					});
					this.oEditTable.setModel(oActivityModelEdit, "activityListModelEdit");
				}
				var oPersId = {
					container: "mycontainer-1",
					item: "myitem-1"
				};
				var oProvider = sap.ushell.Container.getService("Personalization").getPersonalizer(oPersId);
				this._oTPC = new TablePersoController({
					table: that.oViewTable,
					componentName: "startv2appli",
					persoService: oProvider
				}).activate();
				var jarVersionModel = new JSONModel();
				this.oModel = this.getOwnerComponent().getModel();
				this.oModel.setUseBatch(false);
				this.getView().setBusy(true);
				this.oModel.read("/ServerStatusCheckSet(Status='X')", {
					success: function (oData, oResponse) {
						jarVersionModel.setData(oData);
						that.oModel.setUseBatch(true);
						that.oDetailPage.setModel(jarVersionModel, "jarVersionModel");
						that.getView().setBusy(false);
					},
					error: function (oData, oResponse) {
						that.oModel.setUseBatch(true);
						that.getView().setBusy(false);
						jQuery.sap.log.error("Error");
					}
				});
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		_onRouteMatched: function (oEvent) {
			var oArgs;
			try {
				if (!this.oDetailPage) {
					this.oDetailPage = this.getView().byId("detailPage");
				}
				if (!this.oIconTabBar) {
					this.oIconTabBar = this.getView().byId("scriptDetails");
				}
				this.oViewModel.setProperty("/mode", "view");
				this.oViewModel.refresh(true);
				this.oDetailPage.setBusy(true);
				this.oEditTable.setBusy(false);
				//Clearing the url parameters
				this._stepData = null;
				// this.oIconTabBar.setSelectedKey("Steps");
				oArgs = oEvent.getParameter("arguments");
				this.sTestcaseName = oArgs.tcname;
				this.sTestcaseVersion = oArgs.version;
				/*jQuery.sap.delayedCall(2000, that, function() {
					that._loadDataOnItemSelect();
				});*/
				//		that.additionaldetailsfunc();
				that._loadDataOnItemSelect();
				that.getAnalyticsAndLogURL();
				that.versionDataDetails();
				that.getView().setBusy(false);
				this.oApp = this.oView.getParent().getParent();
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		/*selectScreenshotsOrDetails: function(oEvent){
			var sKey = oEvent.getParameter("key");
			if(sKey === "stepDetailsKey"){
				if (!that.oGetStepLogDetailsError) {
					that.oGetStepLogDetailsError = sap.ui.xmlfragment("startv2appli.fragment.GetLogData", that);
				}
			}else{
				if (!this.allScreenshotsDetailsDialog) {
					this.allScreenshotsDetailsDialog = sap.ui.xmlfragment("allScreenshotsDetailsDialog", "startv2appli.fragment.allScreenshotsDetailsDialog", this);
					this.getView().addDependent(this.allScreenshotsDetailsDialog);
				}
			}
			
		},*/
		_loadDataOnItemSelect: function () {
			var sUrl, sTestcaseName, sTestcaseVersion, sCustomCodeXML, sCode;
			var aFilters = [];
			var splitApp = that.getView().getParent().getParent();
			try {
				sTestcaseName = this.sTestcaseName;
				sTestcaseVersion = this.sTestcaseVersion;
				if (!(sTestcaseName && sTestcaseVersion)) {
					this.oDetailPage.setBusy(false);
					return;
				}
				this.clearModel(this.oTestcaseDetailsModel);
				that.mCustomCodeMap.clear();
				that.mCustomCodeEditMap.clear();
				if (sTestcaseName === sTestcaseVersion && sTestcaseName === "null") {
					// Case when there are no test cases for a given user
					var oActivityModel = this.oViewTable.getModel("activityListModel");
					oActivityModel.setProperty("/activity", []);
					var oActivityModelEdit = this.oEditTable.getModel("activityListModelEdit");
					oActivityModelEdit.setProperty("/activity", []);

					this.oTestcaseData = null;
					this.oDetailPage.setBusy(false);
					return;
				}
				aFilters.push(new sap.ui.model.Filter("TestcaseName", sap.ui.model.FilterOperator.EQ, sTestcaseName));
				aFilters.push(new sap.ui.model.Filter("Version", sap.ui.model.FilterOperator.EQ, sTestcaseVersion));
				sUrl = "/CustomStepsSet";
				this.ODataHelper.callOData(this.getOwnerComponent().getModel(), sUrl, "GET", {
						filters: aFilters
					})
					.then(function (oData) {
						that.aCustomCodeArray = oData.results;
						if (that.mCustomCodeMap.size > 0) {
							// Failsafe - already cleared above
							that.mCustomCodeMap.clear();
						}
						// Done to avoid parsing and to ensure that the data type is same in save functionality
						jQuery.each(that.aCustomCodeArray, function (iArrIndex, oCustomCode) {
							delete oCustomCode.__metadata;
							sCustomCodeXML = oCustomCode.CodeLines;
							oCustomCode.modified = false;
							// Always store the Base64 encoded custom code in the custom code array
							sCode = btoa(that.XMLUtils.parseCustomCodeXML(sCustomCodeXML).customCodeLines);
							oCustomCode.CodeLines = sCode;
							if (!that.mCustomCodeMap.has(oCustomCode.MethodId)) {
								that.mCustomCodeMap.set(oCustomCode.MethodId, oCustomCode);
							}

						});
						// that.aCustomCodeEditArray = jQuery.extend(true, [], that.aCustomCodeArray);
						that.mCustomCodeEditMap = new Map(that.mCustomCodeMap);
					})
					.catch(function (oError) {
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						jQuery.sap.log.error(sResponseMessage);
					});

				sUrl = "/Test_CaseSet(TestcaseName='" + sTestcaseName + "',Version='" + sTestcaseVersion + "')";
				this.ODataHelper.callOData(this.getOwnerComponent().getModel(), sUrl, "GET")
					.then(
						jQuery.proxy(that._displayTestcaseDetails, that)
					).catch(function (oError) {
						if (!that.oDetailPage) {
							that.oDetailPage = that.oView.byId("detailPage");
						}
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						sap.m.MessageToast.show(sResponseMessage);
						that.oDetailPage.setBusy(false);
						splitApp.setBusy(false);
					});
				/*this.getModel().read(sUrl, {
					aync: true,
					success: jQuery.proxy(that._displayTestcaseDetails, that),
					error: function() {
						if (!that.oDetailPage) {
							that.oDetailPage = that.oView.byId("detailPage");
						}
						that.oDetailPage.setBusy(false);
					}
				});*/
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
				splitApp.setBusy(false);
			}
		},
		setLATDetailsForTestCase: function (testCaseID) {
			var splitApp = that.getView().getParent().getParent();
			var masterPage = splitApp.getMasterPages()[0];
			var userPerfModel = masterPage.getModel("userPrefModel");
			var languageSettings = userPerfModel.getProperty("/LanguageTest");
			if (languageSettings) {

				if (languageSettings === "X") {
					this.isLATSettingsOn = true;
					//	console.log("getLATDetails " + this.oTestcaseData.TestcaseId);
					that.getLATDetails(testCaseID);
				} else {
					this.isLATSettingsOn = false;
				}

				that.oTestcaseDetailsModel.setProperty("/isLATSettingsEnabled", this.isLATSettingsOn);
				//this.getSelectedLanguagesForTestCase();
				//console.log("display test case " + this.oTestcaseDetailsModel.getProperty("/isLATExecutionMode"));
			}
		},
		setPerfDetailsForTestCase: function(testCaseID) {
			var splitApp = that.getView().getParent().getParent();
			var masterPage = splitApp.getMasterPages()[0];
			var userPerfModel = masterPage.getModel("userPrefModel");
			var perfSettings = userPerfModel.getProperty("/Performance");
			if (perfSettings) {
				this.isPerfSettingsOn = true;
				that.getPerfDetails(testCaseID);
			}else{
				this.isPerfSettingsOn = false;
			}
			that.oTestcaseDetailsModel.setProperty("/isPerfSettingsEnabled", this.isPerfSettingsOn);
		},		

		getPerfDetails: function(testCaseID) {
			var supaDataSettingsURL = "/SUPADataSettingsSet('" + testCaseID + "')";
			this.getOwnerComponent().getModel().read(supaDataSettingsURL, {
				async: true,
				success: function(oData, oResponse) {
					if (oData.Testcasename !== "" && oData.Version !== "") {
						that.oTestcaseDetailsModel.setProperty("/validPerfDetails", true);
						that.getView().byId("perfDetailsBtn").setType(sap.m.ButtonType.Accept);
					} else {
						that.oTestcaseDetailsModel.setProperty("/validPerfDetails", false);
						that.getView().byId("perfDetailsBtn").setType(sap.m.ButtonType.Reject);
					}

				},
				error: function(oError) {
					that.getView().byId("perfDetailsBtn").setType(sap.m.ButtonType.Reject);
				}
			});
		},		
		_displayTestcaseDetails: function (oData) {
			var oStepData, sVariantData;
			var sTestcaseName, sTestcaseVersion, sDescription, sUiTech, sSdc,
				sTargetSystem, sVariantXml, sSoftwareComponent, sRelease, sTransportPackage, stestcaseActiveStatus, sUserDefinedTargetSystem,
				sSPlevel;
			var iActivityListSize;
			var oActivityModel, oActivityModelEdit;
			var splitApp = that.getView().getParent().getParent();
			try {
				if (!this.oDetailPage) {
					this.oDetailPage = this.oView.byId("detailPage");
				}
				this.oDetailPage.setBusy(false);
				splitApp.setBusy(false);
				if (!oData) {
					jQuery.sap.log.error("No data obtained. Service failure?");
					return;
				}
				this.oTestcaseData = oData;
				sTestcaseName = oData.TestcaseName;
				sTestcaseVersion = oData.Version;
				this.sTestcaseName = sTestcaseName;
				this.sTestcaseVersion = sTestcaseVersion;
				sDescription = oData.Description;
				sUiTech = oData.UiTechnology;

				//	console.log("Test Case id " + this.oTestcaseData.TestcaseId);
				that.setLATDetailsForTestCase(this.oTestcaseData.TestcaseId);
				that.setPerfDetailsForTestCase(this.oTestcaseData.TestcaseId);
				if (this.XMLUtils) {
					this.XMLUtils.sUiTechnology = sUiTech;
				}
				sSdc = oData.Sdc;
				sTargetSystem = oData.TgtSystem;
				sVariantXml = oData.VariantXml;
				sSoftwareComponent = oData.SoftwareCompone;
				sRelease = oData.SysRelease;
				sSPlevel = oData.SpLevel;
				sTransportPackage = oData.TransportPkg;
				stestcaseActiveStatus = oData.TestcaseActiveStatus;
				sVariantData = oData.testdatavar;
				sUserDefinedTargetSystem = oData.UserTarget;
				/*this.oTestcaseDetailsModel = new JSONModel({
					testcaseName: sTestcaseName,
					testcaseVersion: sTestcaseVersion,
					testcaseDescription: sDescription,
					uiTech: sUiTech,
					systemData: sSdc,
					targetSystem: sTargetSystem,
					variantXml: sVariantXml
				});*/
				var oJsonData = {
					testcaseName: sTestcaseName,
					testcaseVersion: sTestcaseVersion,
					testcaseDescription: sDescription,
					uiTech: sUiTech,
					systemData: sSdc,
					targetSystem: sTargetSystem,
					variantXml: sVariantXml,
					softwareComponent: sSoftwareComponent,
					release: sRelease,
					SpLevel: sSPlevel,
					userTarget: sUserDefinedTargetSystem,
					sPackage: sTransportPackage,
					sPackageCopy: "$TMP",
					testcaseVersionCopy: sTestcaseVersion,
					testcaseActiveStatus: stestcaseActiveStatus,
					variantData: sVariantData,
					isDebugMode: false
				};
				this.oTestcaseDetailsModel.setData(oJsonData, true);
				this.getView().setModel(this.oTestcaseDetailsModel, "testcaseDetailsModel");
				if (sVariantXml) {
					try {
						oStepData = this.XMLUtils.parseTCXML(decodeURIComponent(atob(sVariantXml)));
						if (Utils.isEmptyObject(oStepData)) {
							oStepData = this.XMLUtils.parseTCXML(atob(sVariantXml));
						}
					} catch (e1) {
						oStepData = this.XMLUtils.parseTCXML(atob(sVariantXml));
					}
				} else {
					oStepData = {
						testData: {},
						testStepsModel: []
					};
				}
				if (!oStepData.testStepsModel) {
					iActivityListSize = 0;
				} else {
					iActivityListSize = oStepData.testStepsModel.length;
				}
				if (iActivityListSize !== 0) {
					var oViewStepData, oEditStepData;
					oViewStepData = jQuery.extend(true, [], oStepData.testStepsModel);
					oActivityModel = new JSONModel({
						"activity": oViewStepData
					});
					oEditStepData = jQuery.extend(true, [], oStepData.testStepsModel);
					oActivityModelEdit = new JSONModel({
						"activity": oEditStepData
					});
				} else {
					oActivityModel = new JSONModel({
						"activity": []
					});
					oActivityModelEdit = new JSONModel({
						"activity": []
					});
				}
				if (!this.oViewTable) {
					this.oViewTable = this.getView().byId("activityListViewTable");
				}
				if (!this.oEditTable) {
					this.oEditTable = this.getView().byId("activityListEditTable");
				}
				this.oViewTable.setModel(oActivityModel, "activityListModel");
				this.oEditTable.setModel(oActivityModelEdit, "activityListModelEdit");
				// Update table title with actions count
				this.updateActionsCount(iActivityListSize);

				var aVariantData = [];
				try {
					aVariantData = JSON.parse(sVariantData);
				} catch (ex) {
					jQuery.sap.log.error(ex);
				}

				this.oVariantsViewTable = this.getView().byId("variantsViewTable");
				this._bindVariantsViewTable(this.oVariantsViewTable, aVariantData);

				this.oVariantsEditTable = this.getView().byId("variantsEditTable");
				this._bindVariantsEditTable(this.oVariantsEditTable, aVariantData);

				this._updateVariantsCount(aVariantData.length);

				//	this.getSelectedLanguagesForTestCase();			

			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		getSelectedLanguagesForTestCase: function () {
			var aVariantData = this.oVariantsEditTable.getModel().getProperty("/");
			var selectedLanguages = [];
			if (aVariantData.columns.indexOf("SAPLANGUAGE") !== -1) {
				for (var i = 0; i < aVariantData.rows.length; i++) {
					if (aVariantData.rows[i]["SAPLANGUAGE"] !== "" && (selectedLanguages.indexOf(aVariantData.rows[i]["SAPLANGUAGE"]) === -1)) {
						selectedLanguages.push(aVariantData.rows[i]["SAPLANGUAGE"]);
					}
				}
			}

			that.oTestcaseDetailsModel.setProperty("/selectedLanguages", selectedLanguages);
		},
		validateVariantsForLATAndFunctionalMode: function () {
			var aVariantData = this.oVariantsEditTable.getModel().getProperty("/");
			var totalVariants = aVariantData.rows.length;
			var totalLanguageVariants = 0;
			var totalSelectedLangVariants = 0;
			var totalSelectedFunctionalVariants = 0;
			var selectedLanguages = [];
			var isEcattDefaultVariantsSelected = false;
			var isPureFunctionalTestCase = false;
			if (aVariantData.columns.indexOf("SAPLANGUAGE") !== -1) {
				//This test case has LAT variants and may have functional variants too
				for (var i = 0; i < totalVariants; i++) {
					if (aVariantData.rows[i]["NAME"] === "ECATTDEFAULT" && aVariantData.rows[i]["SEL_EXEC"] === "X") {
						isEcattDefaultVariantsSelected = true;

					}

					if (aVariantData.rows[i]["SAPLANGUAGE"] !== "") {
						if (selectedLanguages.indexOf(aVariantData.rows[i]["SAPLANGUAGE"]) === -1) {
							selectedLanguages.push(aVariantData.rows[i]["SAPLANGUAGE"]);
						}

						totalLanguageVariants++;
						if (aVariantData.rows[i]["SEL_EXEC"] === "X" && aVariantData.rows[i]["NAME"] !== "ECATTDEFAULT") {
							totalSelectedLangVariants++;
						}

					} else {
						if (aVariantData.rows[i]["SEL_EXEC"] === "X") {
							totalSelectedFunctionalVariants++;
						}

					}
				}
			} else {
				isPureFunctionalTestCase = true;

				if (aVariantData.rows[0]["NAME"] === "ECATTDEFAULT" && aVariantData.rows[0]["SEL_EXEC"] === "X") {
					isEcattDefaultVariantsSelected = true;

				}
			}
			var errorMsg = "";
			var warningMsg = "";

			if (executionMode === "language") {
				if (isEcattDefaultVariantsSelected === false) {
					errorMsg += "ECATTDEFAULT variant must be selected for execution in Langauge mode. ";
				}
				if (totalSelectedLangVariants > 0) {
					errorMsg += "All the langauge variants(except ECATTDEFAULT) must be un-selected for execution in Language Mode. ";
				} else if (totalSelectedFunctionalVariants > 0) {
					errorMsg +=
						"Chosen Execution Mode is Language, but there are selected functional variants available in the test case. Remove the selections for functional variants to continue.";
				} else if (selectedLanguages.length === 0) {
					errorMsg += "No language variants available for execution in Language Mode";
				} else if (selectedLanguages.length === 1 && selectedLanguages.indexOf("EN") !== -1) {
					errorMsg += "Only English language variants available for execution in Language Mode. Please add more languages.";
				} else if (totalVariants > selectedLanguages.length) {
					errorMsg +=
						"Chosen Execution Mode is Language, but there are functional variants available in the test case without any language parameter or there multiple variants with same language. Remove the functional variants/duplicate language variants to continue.";
				}

			} else if (executionMode === "functional" && !isPureFunctionalTestCase) {
				if (totalSelectedLangVariants > 0) {
					errorMsg +=
						"[ERROR] Execution for different languages is supported only in Language Mode but the selected mode is Functional. The test case contains language variants selected for execution hence cannot be executed. Remove the selections for language variants to continue.";
				} else if (totalLanguageVariants > 0) {
					warningMsg +=
						"[WARNING]Execution will continue in Functional mode. All the available language variants will be discarded during execution.";
				}
			}

			/*	if(msg !== "")
				{
					console.log("Validation for LAT and functional " + msg);
				}*/

			if (errorMsg !== "") {

				sap.ui.core.Fragment.byId("executeWithParameter", "executionModeCombo").setValueState(sap.ui.core.ValueState.Error);
				sap.ui.core.Fragment.byId("executeWithParameter", "executionModeCombo").setValueStateText(errorMsg);

				sap.ui.core.Fragment.byId("executeWithParameter", "executeTestCase").setEnabled(false);
			} else if (warningMsg !== "") {

				sap.ui.core.Fragment.byId("executeWithParameter", "executionModeCombo").setValueState(sap.ui.core.ValueState.Warning);
				sap.ui.core.Fragment.byId("executeWithParameter", "executionModeCombo").setValueStateText(warningMsg);

				sap.ui.core.Fragment.byId("executeWithParameter", "executeTestCase").setEnabled(true);

			} else {

				sap.ui.core.Fragment.byId("executeWithParameter", "executionModeCombo").setValueState(sap.ui.core.ValueState.None);

				sap.ui.core.Fragment.byId("executeWithParameter", "executeTestCase").setEnabled(true);
			}
		},
		onUserActionNavigate: function (oEvent) {
			var oButton;
			// var oRegExp;
			var oNavContainer;
			var sId;
			// var sMatchedId;
			var sPageId;
			// var aMatches;
			try {
				oButton = oEvent.getSource();
				sId = oButton.getId();
				// oRegExp = /__xmlview[\d]*--([\w]+)/gi;
				// aMatches = oRegExp.exec(sId);
				// sMatchedId = aMatches[1];
				oNavContainer = this.getView().byId("userActionNavContainer");
				/*switch (sMatchedId) {
					case "lastLogsBtn":
						sPageId = "lastLogPage";
						break;
					case "analyticsBtn":
						sPageId = "analyticsPage";
						break;
					default:
						sPageId = "stepsPage";
						break;
				}*/
				// We can safely ignore the below ES Lint warning as it is a polyfill to support older JS versions
				if (!String.prototype.includes) {
					String.prototype.includes = function (search, start) {
						"use strict";
						if (typeof start !== "number") {
							start = 0;
						}

						if (start + search.length > this.length) {
							return false;
						} else {
							return this.indexOf(search, start) !== -1;
						}
					};
				}

				if (sId.includes("lastLogsBtn")) {
					sPageId = "lastLogPage";
				} else if (sId.includes("analyticsBtn")) {
					sPageId = "analyticsPage";
				} else {
					sPageId = "stepsPage";
				}
				oNavContainer.to(this.getView().byId(sPageId));
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		handleExecutionModeChange: function (oEvent) {
			executionMode = oEvent.getSource().getSelectedKey();
			var isLanguageExecutionMode = false;
			if (executionMode === "language") {
				isLanguageExecutionMode = true;
			/*	sap.ui.core.Fragment.byId("executeWithParameter", "MessageStrip--checkExportSteps").setVisible(true);*/
			}/* else {
				sap.ui.core.Fragment.byId("executeWithParameter", "MessageStrip--checkExportSteps").setVisible(false);
			}*/
			var isPerfExecutionMode = false;
			if (executionMode === "performance") {
				isPerfExecutionMode = true;
			}			
			this.oTestcaseDetailsModel.setProperty("/isLATExecutionMode", isLanguageExecutionMode);
			this.oTestcaseDetailsModel.setProperty("/isPerfExecutionMode", isPerfExecutionMode);
			this.validateVariantsForLATAndFunctionalMode();
		},
		
		handleBrowserChange: function (oEvent) {
			var browser = oEvent.getParameter("selectedItem").getProperty("key");
			if (browser === "IE") {
				// this.getView().byId("MessageStrip--MaintainIESettings").setVisible(true);
				try {
					sap.ui.getCore().byId("MessageStrip--MaintainIESettings").setVisible(true);
				} catch (exa) {
					sap.ui.core.Fragment.byId("executeWithParameter", "MessageStrip--MaintainIESettings").setVisible(true);
				}
			} else {
				// this.getView().byId("MessageStrip--MaintainIESettings").setVisible(false);
				try {
					sap.ui.getCore().byId("MessageStrip--MaintainIESettings").setVisible(false);
				} catch (exb) {
					sap.ui.core.Fragment.byId("executeWithParameter", "MessageStrip--MaintainIESettings").setVisible(false);
				}
			}
		},
		getLATDetails: function (testCaseID) {
			var latSettingsURL = "/LATSettingsSet('" + testCaseID + "')";
			var selectedLanguages = that.oTestcaseDetailsModel.getProperty("/selectedLanguages");
			this.getOwnerComponent().getModel().read(latSettingsURL, {
				async: true,
				success: function (oData, oResponse) {

					//var jsonModel = new sap.ui.model.json.JSONModel(oResponse.data);
					//console.log(oResponse.data);
					that.oTestcaseDetailsModel.setProperty("/appName", oData.AppName);
					that.oTestcaseDetailsModel.setProperty("/appComponent", oData.AppComponent);
					that.oTestcaseDetailsModel.setProperty("/translationSys", oData.TranslationSys);
					that.oTestcaseDetailsModel.setProperty("/gtpTestPlan", oData.GtpTestPaln);
					that.oTestcaseDetailsModel.setProperty("/testSys", oData.TestSys);
					if (oData.AppName !== "" && oData.AppComponent !== "" && oData.TestSys !== "") {
						that.oTestcaseDetailsModel.setProperty("/validLanguageDetails", true);
						that.getView().byId("latDetailsBtn").setType(sap.m.ButtonType.Accept);
					} else {
						that.oTestcaseDetailsModel.setProperty("/validLanguageDetails", false);
						that.getView().byId("latDetailsBtn").setType(sap.m.ButtonType.Reject);
					}

				},
				error: function (oError) {

					that.showErrorMessage("Could not retrieve language settings data");
					that.getView().byId("latDetailsBtn").setType(sap.m.ButtonType.Reject);

				}
			});
		},

		onExecute: function (oEvent) {
			if (!this.oTestcaseData) {
				MessageBox.error("Not a valid test case. Cannot execute");
				return;
			}
			this.oDetailPage.setBusy(true);
			this.getLATDetails(this.oTestcaseData.TestcaseId);
			this.getSelectedLanguagesForTestCase();
			this.oTestcaseDetailsModel.setProperty("/systemData", this.oTestcaseData.Sdc);
			this.oTestcaseDetailsModel.setProperty("/execSystemData", this.oTestcaseData.Sdc);
			this.oTestcaseDetailsModel.setProperty("/targetSystem", this.oTestcaseData.TgtSystem);
			this.oTestcaseDetailsModel.setProperty("/execTargetSystem", this.oTestcaseData.TgtSystem);
			this.oTestcaseDetailsModel.setProperty("/variantXml", this.oTestcaseData.VariantXml);
			this.oTestcaseDetailsModel.setProperty("/isHeadlessMode", false);
			this.oTestcaseDetailsModel.setProperty("/isLATExecutionMode", false);
			this.oTestcaseDetailsModel.setProperty("/isDebugMode", false);
			this.oTestcaseDetailsModel.setProperty("/isDebugValid", true);
			this.oTestcaseDetailsModel.setProperty("/debugSteps", "");

			var userNameUrl = "/TargetSystemSet";
			var sdcFilter = new sap.ui.model.Filter("Sdc", sap.ui.model.FilterOperator.EQ, this.oTestcaseData.Sdc);
			var targetSystemFilter = new sap.ui.model.Filter("Testsystem", sap.ui.model.FilterOperator.EQ, this.oTestcaseData.TgtSystem);
			var oStepData = {};
			try {
				oStepData = that.XMLUtils.parseTCXML(decodeURIComponent(atob(this.oTestcaseDetailsModel.getProperty("/variantXml"))));
			} catch (ex) {
				oStepData = that.XMLUtils.parseTCXML(atob(this.oTestcaseDetailsModel.getProperty("/variantXml")));
			}
			that.getOwnerComponent().getModel().read(userNameUrl, {
				filters: [sdcFilter, targetSystemFilter],
				async: true,
				success: function (oData, oResponse1) {
					that.oDetailPage.setBusy(false);
					var oModel = new sap.ui.model.json.JSONModel();
					oModel.setData(oData);
					var result = oModel.getProperty("/results");
					var sExecUser;
					if (!result || result.length === 0) {
						sExecUser = "";
					} else {
						sExecUser = result[0].HttpUser;
					}
					that.oTestcaseDetailsModel.setProperty("/execUsername", sExecUser);
					var surl = oStepData.testData.completeUrl;
					var aUrlParams = oStepData.testData.finalParameter;
					var sUrlParams = "";
					if (aUrlParams.length > 0) {
						jQuery.each(aUrlParams, function (iIndex, oParameter) {
							var sParamName = oParameter.TestplanName === undefined ? "" : oParameter.TestplanName;
							var sParamValue = oParameter.urlvalue === undefined ? "" : oParameter.urlvalue;
							if ((sParamName === "TESTINGMODE" && sParamValue === "") || (sParamName === "" && sParamValue === "")) {
								// Do not add empty TESTINGMODE params and if surl is empty
							} else {
								sUrlParams = sUrlParams.concat(sParamName).concat("=").concat(sParamValue);
								if (iIndex < aUrlParams.length - 1) {
									sUrlParams = sUrlParams.concat("&");
								}
							}
						});
					}

					if (sUrlParams.length > 0) {
						if (surl.indexOf("#") !== -1) {
							if (surl.indexOf("?") !== -1) {
								sUrlParams = "&" + sUrlParams;
								surl = that.utils.insertSubstring(surl, surl.indexOf("#"), 0, sUrlParams);
							} else {
								sUrlParams = "?" + sUrlParams;
								surl = that.utils.insertSubstring(surl, surl.indexOf("#"), 0, sUrlParams);
							}
						} else {
							if (surl.indexOf("?") !== -1) {
								sUrlParams = "&" + sUrlParams;
								surl = that.utils.insertSubstring(surl, surl.length, 0, sUrlParams);
							} else {
								sUrlParams = "?" + sUrlParams;
								surl = that.utils.insertSubstring(surl, surl.length, 0, sUrlParams);
							}
						}
					}

					/*	if (sUrlParams.length > 0) {
							surl = surl + "?" + sUrlParams;
						}*/
					that.oTestcaseDetailsModel.setProperty("/execURL", surl);
					that.getOwnerComponent().getModel().read("/UserPreferencesSet('xyz')", {
						success: function (oData1, Response) {
							var sBrowser = oData1.Browser;
							var key;
							if (sBrowser === undefined) {
								sBrowser = "Chrome";
							}
							switch (sBrowser.toLowerCase()) {
							case "iexplorer":
								key = "IE";
								sap.ui.core.Fragment.byId("executeWithParameter", "MessageStrip--MaintainIESettings").setVisible(true);
								break;
							case "firefox":
								key = "Firefox";
								break;
								//case "android-chrome":
								//	key = "Android_Chrome";
								//	break;
							default:
								key = "Chrome";
								break;
							}
							that.oTestcaseDetailsModel.setProperty("/browser", key);
						},
						error: function (error) {
							var sResponseMessage = that.Utils.getErrorMessage(error);
							if (sResponseMessage.indexOf("Resource not found for segment 'UserPreferences'") !== -1) {
								sResponseMessage =
									"As you are a new START user , please set your user preferences from the 'User Preferences' setting and proceed with execution.";
							}
							MessageBox.error(sResponseMessage, {
								title: "New START User",
								onClose: null,
								styleClass: "",
								initialFocus: null,
								textDirection: sap.ui.core.TextDirection.Inherit
							});

							that.oExecuteDialog.close();
							that.oExecuteDialog.destroy();
							that.oExecuteDialog = null;
							//	MessageBox.error(sResponseMessage);
							//sap.m.MessageToast.show(sResponseMessage);
						}

					});

					if (!that.oExecuteDialog) {

						that.oDetailPage.setBusy(false);
						that.oExecuteDialog = sap.ui.xmlfragment("executeWithParameter",
							"startv2appli.fragment.executeWithParameter",
							that
						);
						that.getView().addDependent(that.oExecuteDialog);
						sap.ui.getCore().getMessageManager().registerObject(sap.ui.core.Fragment.byId("executeWithParameter", "debugSteps"), true);
						that.oExecuteDialog.setModel(that.oTestcaseDetailsModel, "testcaseDetails");
					}
					if (!that.oExecuteDialog.isOpen()) {
						that.oDetailPage.setBusy(false);
						that.oExecuteDialog.open();
						executionMode = "functional";
						that.validateVariantsForLATAndFunctionalMode();
					}
				},
				error: function (oError) {
					that.oDetailPage.setBusy(false);
				}
			});
		},
		onExecuteSwitchStateChange: function (oEvent) {
			var state = oEvent.getSource().getState();
			this.oTestcaseDetailsModel.setProperty("/isHeadlessMode", state);
			this.oTestcaseDetailsModel.setProperty("/browser", "Chrome");
			sap.ui.core.Fragment.byId("executeWithParameter", "MessageStrip--MaintainIESettings").setVisible(false);
		},
		onStartExecution: function (oEvent) {

			var sSdc;
			var sRfc;
			var sUrl;
			var sBrowser;
			var sTestcaseName;
			var sTestcaseVersion;
			var oExecuteData;
			var bIsChrome;
			var bIsFirefox;
			var bIsIE;
			var bIsAndroidChrome;
			var bIsHeadlessMode;
			var bIsLATExecutionMode;
			var aVariantsExecData = [];

			this.oModel = this.getOwnerComponent().getModel();
			this.oModel.setUseBatch(false);
			this.oExecuteDialog.setBusy(true);
			this.oModel.read("/ServerStatusCheckSet(Status='X')", {
				success: function (oData, oResponse) {
					if (oData.Status.toLowerCase() === "f") {
						that.oExecuteDialog.setBusy(false);
						MessageBox.error(
							new sap.m.FormattedText({
								htmlText: "START 2.0 service is not up and running. Please follow the installation process mentioned in the <a href='https://wiki.wdf.sap.corp/wiki/display/STARTtool/START+Installation'>START 2.0 Wiki</a>."
							})
						);
						that.getOwnerComponent().getModel().setUseBatch(true);
						return;
					} else
					if (oData.Status.toLowerCase() === "t") {
						that.oExecuteDialog.setBusy(false);
						try {
							sSdc = that.oTestcaseDetailsModel.getProperty("/execSystemData");
							sRfc = that.oTestcaseDetailsModel.getProperty("/execTargetSystem");
							sUrl = that.oTestcaseDetailsModel.getProperty("/execURL");
							bIsLATExecutionMode = that.oTestcaseDetailsModel.getProperty("/isLATExecutionMode");
							bIsHeadlessMode = that.oTestcaseDetailsModel.getProperty("/isHeadlessMode");
							var sDebugSteps = "[" + that.oTestcaseDetailsModel.getProperty("/debugSteps") + "]";
							sTestcaseName = that.oTestcaseData.TestcaseName;
							sTestcaseVersion = that.oTestcaseData.Version;
							bIsChrome = bIsFirefox = bIsIE = bIsAndroidChrome = false;
							sBrowser = that.oTestcaseDetailsModel.getProperty("/browser");
							if (!(sSdc && sRfc && sTestcaseName && sTestcaseVersion)) {
								if (!sSdc) {
									MessageBox.alert("Please select System Data Container.", {
										title: "Invalid Selection"
									});
									return;
								} else if (!sRfc) {
									MessageBox.alert("Please select a Target System.", {
										title: "Invalid Selection"
									});
									return;
								} else {
									that.oExecuteDialog.close();
									that.oExecuteDialog.destroy();
									that.oExecuteDialog = null;
									sap.m.MessageToast.show("Error occured! Please try again later!");
								}
							}
							if (bIsLATExecutionMode) {
								//do something relevant for LAT
							}
							if (bIsHeadlessMode) {
								bIsChrome = true;
								sap.m.MessageToast.show("Execution will continue in headless mode (in the background). Please wait...");
							} else {
								switch (sBrowser) {
								case "IE":
									bIsIE = true;
									break;
								case "Firefox":
									bIsFirefox = true;
									break;
								case "Android_Chrome":
									bIsAndroidChrome = true;
									break;
								default:
									bIsChrome = true;
									break;
								}
							}

							//variants data for execution
							if (that.oVariantsExecTable) {
								aVariantsExecData = that.oVariantsExecTable.getModel().getProperty("/").rows;
							} else {
								aVariantsExecData = that.oVariantsViewTable.getModel().getProperty("/").rows;
							}

							if (!aVariantsExecData) {
								aVariantsExecData = [];
							}

							/*
							//Commented because the variant feature is not completed from ABAP
							if (aVariantsExecNames.length === 0) {
								MessageBox.alert(that.resourceBundle.getText("XMSG_NO_VAR_SELECTED"), {
									title: "Invalid Selection"
								});
								return;
							}*/
							var execMode = "F";
							if (executionMode === "language") {
								execMode = "L";
							}
							else if (executionMode === "performance") {
								execMode = "P";
							}
							oExecuteData = {
								"TestcaseName": sTestcaseName,
								"Chrome": bIsChrome,
								"Lognr": "0000000000",
								"Version": sTestcaseVersion,
								"Ie": bIsIE,
								"IpAddress": "",
								"Firefox": bIsFirefox,
								"AndroidChrome": bIsAndroidChrome,
								"Sdc": sSdc,
								"TgtSystem": sRfc,
								"Url": sUrl,
								"headlessMode": bIsHeadlessMode,
								"ExecutionMode": execMode,
								"debug": sDebugSteps
									//	"vartoexec": sVarToExec
									//	"latMode":bIsLATExecutionMode

							};
							that.oExecuteDialog.close();
							that.oExecuteDialog.destroy();
							that.oExecuteDialog = null;
							//unset the variants execution table
							delete that.oVariantsExecTable;
							that.aExecVariants = [];
							that.execVariantCounter = 0;
							var variants = that.getView().byId("variantsViewTable").getModel().getData().rows;
							variants.forEach(function (variant) {
								if (variant.SEL_EXEC === "X") {
									that.aExecVariants.push(variant);

								}
							});
							that.execVariantCounter++;
							jQuery.sap.delayedCall(1000, that, function () {
								that.getOwnerComponent().getModel().setUseBatch(false);
								that.executeTC(oExecuteData, sTestcaseName, sTestcaseVersion, that.aExecVariants[0].NAME);
							});

						} catch (e) {
							//unset the variants execution table
							delete that.oVariantsExecTable;
							jQuery.sap.log.error("An exception occured: " + e.message);
						}
					}
				},
				error: function (oData, oResponse) {
					MessageBox.error(
						new sap.m.FormattedText({
							htmlText: "START 2.0 service is not up and running. Please follow the installation process mentioned in the <a href='https://wiki.wdf.sap.corp/wiki/display/STARTtool/START+Installation'>START 2.0 Wiki</a>."
						})
					);
					that.getOwnerComponent().getModel().setUseBatch(true);
					return;
				}
			});
		},
		executeTC: function (executeData, testCasename, version, variantName) {
			// var logXml;
			var sBusinessObjId;

			function pollForLogXml(sIntervalId, startTime, LogNumber, execVersion) {
				var sUrl = "/AuditLogSet(Lognr='" + LogNumber + "')";
				that.ODataHelper.callOData(that.getOwnerComponent().getModel(), sUrl, "GET")
					.then(function (oData) {
						sBusinessObjId = oData.BusinessObjId;
						if (sBusinessObjId === "END") {
						//	that.oIconTabBar.setSelectedKey("Logs");
							that.oDetailPage.setBusy(false);
							that.getOwnerComponent().getModel().setUseBatch(true);
							if (that.isLanguageExecutionMode === true) {
								sap.m.MessageToast.show(
									"Execution completed for English for test case "+testCasename+" and Version: "+version+". Test case will be executed in other languages and logs will be updated in the Log History"
								);
								that.isLanguageExecutionMode = false;

							} else {
								if (that.execVariantCounter === that.aExecVariants.length) {
									sap.m.MessageToast.show("Execution completed for test case "+testCasename+".The log is available in the Last Log/Log History with log number: "+LogNumber);
								} else {
									sap.m.MessageToast.show("Execution completed for variant : " + that.aExecVariants[that.execVariantCounter - 1].NAME +
										".\nExecution of variant : " + that.aExecVariants[that.execVariantCounter].NAME + " is starting.");
								}
							}

							var bCompact = !!that.getView().$().closest(".sapUiSizeCompact").length;
							if (execVersion === "") {
								MessageBox.information(
									"Your Testcase execution is completed but executed version could not be determined", {
										styleClass: bCompact ? "sapUiSizeCompact" : ""
									}
								);
							} else if (version !== execVersion) {
								MessageBox.information(
									"Your Testcase execution is completed. Please find the logs in.\n Testcase : " + testCasename + "\nVersion : " +
									execVersion, {
										styleClass: bCompact ? "sapUiSizeCompact" : ""
									}
								);
							}
							// that.oTestcaseDetailsModel.setProperty("/testcaseActiveStatus ", true);
							that.getView().getModel("testcaseDetailsModel").setProperty("/testcaseActiveStatus", true);
							that.getView().getModel("testcaseDetailsModel").refresh(true);
							// logXml = oData.AuditLogXml;
							that.getAnalyticsAndLogURL();
							jQuery.sap.clearIntervalCall(sIntervalId);
							that.execVariantCounter++;
							if (that.execVariantCounter > that.aExecVariants.length) {
								return;
							}
							that.executeTC(executeData, testCasename, version, that.aExecVariants[that.execVariantCounter - 1].NAME);
						}
					}).catch(function (oError) {
						that.getOwnerComponent().getModel().setUseBatch(true);
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						jQuery.sap.log.error(sResponseMessage);
						executionMode = "functional";
					});
				// Uncomment the following snippet if a timeout is required for execution
				/*if ((Date.now() - startTime) > 180000) {
					jQuery.sap.clearIntervalCall(sIntervalId);
					that.oDetailPage.setBusy(false);
				}*/
			}

			function retryEcattLogFetch(oDetails) {
				jQuery.sap.delayedCall(2000, that, function () {
					// Read on EcattLogSet with filters to retrieve any error messages
					that.getModel().read(oDetails.sECattErrorLogUrl, {
						filters: [new sap.ui.model.Filter({
							path: "Logid",
							operator: sap.ui.model.FilterOperator.EQ,
							value1: oDetails.LogNumber
						})],
						success: function (oEcattData2, response2) {
							oDetails.execVersion = oEcattData2.results[0] === undefined ? "" : oEcattData2.results[0].Version;
							var sIntervalId = jQuery.sap.intervalCall(5000, that, function () {
								pollForLogXml(sIntervalId, oDetails.startTime, oDetails.LogNumber, oDetails.execVersion);
							});
						},
						error: function (oError) {
							/*MessageBox.error(that.Utils.getErrorMessage(oError));
							var sIntervalId = jQuery.sap.intervalCall(5000, that, function () {
								pollForLogXml(sIntervalId, oDetails.startTime, oDetails.LogNumber, oDetails.execVersion);
							});*/
							// There is an ECATT error. Parse and show error message
							that.getOwnerComponent().getModel().setUseBatch(true);
							that.oDetailPage.setBusy(false);
							var sResponseMessage = that.Utils.getErrorMessage(oError);
							MessageBox.error(sResponseMessage);
							if (oDetails.TestcaseName) {
								// Delete the entry by calling DELETE of tempExecuteDataSet
								var sTempDeleteUrl = that.getModel().createKey("/TempExecuteDataSet", {
									TestcaseName: oDetails.TestcaseName,
									Version: oDetails.Version,
									IpAddress: oDetails.IpAddress
								});
								that.getModel().remove(sTempDeleteUrl);
							}
						}
					});
				});
			}

			
			// Create on TempExecuteDataSet to get the log XML
			that.getModel().setUseBatch(false);
			that.ODataHelper.callOData(that.getOwnerComponent().getModel(), "/TempExecuteDataSet", "POST", {}, executeData)
				.then(function (oData) {
					that.getModel().setUseBatch(true);
					var LogNumber = oData.Lognr;
					var ipAddress = oData.IpAddress;
					that.oDetailPage.setBusy(false);
			        sap.m.MessageToast.show("Execution triggered for test case: "+testCasename+" and Version: "+version+".The log will be available in the Last Log/Log History after executions with log number: "+LogNumber);
					var exeServUrl = "/ExecuteTestcaseSet(TestcaseName='" + testCasename + "',Version='" + version + "',vartoexec='" + variantName +
						"')";
					// Read on ExecuteTestcaseSet to trigger execution
					// Received a response only after execution was completed previously.
					// Now we get a response back without waiting for execution
					that.ODataHelper.callOData(that.getOwnerComponent().getModel(), exeServUrl, "GET")
						.then(function (oTempData) {
							var sECattErrorLogUrl = "/EcattLogSet";
							var aFilters = [];
							aFilters.push(new sap.ui.model.Filter({
								path: "config",
								operator: sap.ui.model.FilterOperator.EQ,
								value1: testCasename
							}));
							aFilters.push(new sap.ui.model.Filter({
								path: "startuser",
								operator: sap.ui.model.FilterOperator.EQ,
								value1: "sy-uname"
							}));
							aFilters.push(new sap.ui.model.Filter({
								path: "startdate",
								operator: sap.ui.model.FilterOperator.EQ,
								value1: "sy-datum"
							}));
							// Delay of 5 seconds to allow sufficient time for eCATT EXECUTE
							jQuery.sap.delayedCall(2000, that, function () {
								var startTime;
								var execVersion;
								// Read on EcattLogSet with filters to retrieve any error messages
								that.getModel().read(sECattErrorLogUrl, {
									filters: aFilters,
									success: function (oEcattData, response) {
										// Start polling for log XML only if success
										startTime = Date.now();
										execVersion = oEcattData.results[0] === undefined ? "" : oEcattData.results[0].Version;
										if (execVersion === "") {
											retryEcattLogFetch({
												sECattErrorLogUrl: sECattErrorLogUrl,
												LogNumber: LogNumber,
												execVersion: execVersion,
												startTime: startTime
											});
										} else {
											var sIntervalId = jQuery.sap.intervalCall(5000, that, function () {
												pollForLogXml(sIntervalId, startTime, LogNumber, execVersion);
											});
										}
									},
									error: function (oError) {
										// Added the below code to handle 'No logs found' error in EcattLogSet when an untested testcase is executed
										retryEcattLogFetch({
											sECattErrorLogUrl: sECattErrorLogUrl,
											LogNumber: LogNumber,
											execVersion: execVersion,
											startTime: startTime,
											TestcaseName: testCasename,
											Version: version,
											IpAddress: ipAddress
										});
										// ECATT error exists. Parse oError and show error on UI
										/*that.getOwnerComponent().getModel().setUseBatch(true);
										that.oDetailPage.setBusy(false);
										var sResponseMessage = that.Utils.getErrorMessage(oError);
										MessageBox.error(sResponseMessage);
										// Delete the entry by calling DELETE of tempExecuteDataSet
										var sTempDeleteUrl = that.getModel().createKey("/TempExecuteDataSet", {
											TestcaseName: testCasename,
											Version: version,
											IpAddress: ipAddress
										});
										that.getModel().remove(sTempDeleteUrl);*/
									}
								});
							});
						})
						.catch(function (oError) {
							that.getOwnerComponent().getModel().setUseBatch(true);
							that.oDetailPage.setBusy(false);
							var sResponseMessage = that.Utils.getErrorMessage(oError);
							MessageBox.error(sResponseMessage, {
								contentWidth: "20%"
							});
						});
				}).catch(function (oError) {
					that.getOwnerComponent().getModel().setUseBatch(true);
					that.oDetailPage.setBusy(false);
					var sResponseMessage = that.Utils.getErrorMessage(oError);
					sap.m.MessageToast.show(sResponseMessage);
				});
			/*this.getModel().create("/TempExecuteDataSet", executeData, {
				async: true,
				success: function(oResponse) {
					var LogNumber = oResponse.Lognr;
					var exeServUrl = "/ExecuteTestcaseSet(TestcaseName='" + testCasename + "',Version='" + version + "')";
					that.getModel().read(exeServUrl, {
						async: true,
						success: function(oData, response) {
							var startTime = Date.now();
							var sIntervalId = jQuery.sap.intervalCall(5000, that, function() {
								pollForLogXml(sIntervalId, startTime, LogNumber);
							});
						},
						error: function(oError) {
							sap.m.MessageToast.show("Error in Executing the test case");
						}
					});
				},
				error: function() {
					sap.m.MessageToast.show("Error in Execution");
				}
			});*/
		},
		onCancelExecute: function (oEvent) {
			//			this.clearModel(this.oTestcaseDetailsModel);
			this.oExecuteDialog.close();
			this.oExecuteDialog.destroy();
			this.oExecuteDialog = null;
			//unset the variants execution table
			delete this.oVariantsExecTable;
		},
		onDownloadXML: function (oEvent) {
			var sOriginalXml = this.oTestcaseDetailsModel.getProperty("/variantXml");
			var oStepData;
			if (sOriginalXml) {
				try {
					oStepData = decodeURIComponent(atob(sOriginalXml));
				} catch (e1) {
					oStepData = atob(sOriginalXml);
				}
				var blob = new Blob([oStepData], {
					type: "text/xml"
				});
				var fileName = this.oTestcaseDetailsModel.getProperty("/testcaseName");
				fileName = fileName + ".xml";
				if (sap.ui.Device.browser.internet_explorer) {
					window.navigator.msSaveBlob(blob, fileName);
				} else {
					var downloadElem = window.document.createElement("a");
					downloadElem.href = window.URL.createObjectURL(blob);
					downloadElem.download = fileName;
					document.body.appendChild(downloadElem);
					downloadElem.click();
				}
			}
		},
		onCopy: function (oEvent) {
			if (!this.oTestcaseData) {
				MessageBox.error("Not a valid test case. Cannot copy!");
				return;
			}
			var oActivityModel = this.oEditTable.getModel("activityListModelEdit");
			var activity = oActivityModel.getProperty("/activity");
			if (!(activity && activity.length > 0)) {
				sap.m.MessageBox.error("Cannot copy an empty test case!");
				return;
			}
			this.oTestcaseDetailsModel.setProperty("/testCopyDescription", this.oTestcaseDetailsModel.getProperty("/testcaseDescription"));
			if (!this.oCopyDialog) {
				this.oCopyDialog = sap.ui.xmlfragment(
					"startv2appli.fragment.CopyTestcase",
					this
				);
				this.oCopyDialog.setModel(this.oTestcaseDetailsModel, "testcaseDetails");
				this.getView().addDependent(this.oCopyDialog);
			}
			if (!this.oCopyDialog.isOpen()) {
				this.oCopyDialog.open();
			}
		},
		onCopyConfirm: function (oEvent) {
			//var that = this;
			var sTestcaseName;
			var sTestcaseVersion;
			var sVariantXml;
			var sUiTech;
			var sDescription;
			var sSdc;
			var sTargetSystem;
			var sSoftwareComponent, sRelease, sTransportPackage, sVariantData, sSPlevel;
			try {
				this.oCopyDialog.setBusy(true);
				sTestcaseName = $.trim(this.oTestcaseDetailsModel.getProperty("/copyToName"));
				sTestcaseVersion = this.oTestcaseDetailsModel.getProperty("/testcaseVersionCopy");
				sVariantXml = this.oTestcaseDetailsModel.getProperty("/variantXml");
				sUiTech = this.oTestcaseDetailsModel.getProperty("/uiTech");
				sDescription = this.oTestcaseDetailsModel.getProperty("/testCopyDescription");
				sSdc = this.oTestcaseDetailsModel.getProperty("/systemData");
				sTargetSystem = this.oTestcaseDetailsModel.getProperty("/targetSystem");
				sUserTarget = this.oTestcaseDetailsModel.getProperty("/userTarget");
				sSoftwareComponent = this.oTestcaseDetailsModel.getProperty("/softwareComponentCopy");
				sRelease = this.oTestcaseDetailsModel.getProperty("/releaseCopy");
				sTransportPackage = this.oTestcaseDetailsModel.getProperty("/sPackageCopy");
				sSPlevel = this.oTestcaseDetailsModel.getProperty("/SpLevelCopy");
				//sVariantData = this.oTestcaseDetailsModel.getProperty("/variantData");

				// Test case name validation
				var oNameValidationRegex = /^[\w]+$/gi;
				var bValid = oNameValidationRegex.test(sTestcaseName);
				if (!bValid) {
					MessageBox.error("Invalid test case name. Can only contain letters, numbers and underscore");
					this.oCopyDialog.setBusy(false);
					return;
				}
				var oVersionValidationRegex = /^[\d]+$/gi;
				var bIsVersionValid = oVersionValidationRegex.test(sTestcaseVersion);
				if (!bIsVersionValid || sTestcaseVersion < 1) {
					MessageBox.error("Enter a valid version");
					this.oCopyDialog.setBusy(false);
					return;
				}
				if (sTestcaseName.indexOf(" ") !== -1) {
					MessageBox.error("Please remove spaces from testcase name");
					this.oCopyDialog.setBusy(false);
					return;
				}
				// Transport package validation for test cases saved in Z or Y package
				if ((sTestcaseName.toUpperCase().startsWith("Z") || sTestcaseName.toUpperCase().startsWith("Y")) && sTransportPackage !== "$TMP") {
					MessageBox.error(this.resourceBundle.getText("MSG_INVALID_PACKAGE"));
					this.oCopyDialog.setBusy(false);
					return;
				}
				if (!sSoftwareComponent && sRelease) {
					MessageBox.error(this.resourceBundle.getText("XMSG_VALID_SOFTWARE_COMPONENT"));
					this.oCopyDialog.setBusy(false);
					return;
				} else if (!sRelease && sSoftwareComponent) {
					MessageBox.error(this.resourceBundle.getText("XMSG_VALID_RELEASE"));
					this.oCopyDialog.setBusy(false);
					return;
				}
				var oCopyPayload = {
					"TestcaseName": sTestcaseName,
					"Version": sTestcaseVersion,
					"Description": sDescription,
					"SoftwareCompone": sSoftwareComponent,
					"SysRelease": sRelease,
					"SpLevel": sSPlevel,
					"UiTechnology": sUiTech,
					"VariantXml": sVariantXml,
					"Sdc": sSdc,
					"TgtSystem": sTargetSystem,
					"TransportPkg": sTransportPackage,
					"TransportReq": "",
					"UserTarget": sUserTarget
				};
				//TODO Remove the custom code from linear xml and post it separately. Only the GUID should be present in the linear XML
				// For now, disallow the copy of a test case that has custom code
				/*	if (this.XMLUtils.hasCustomCode(sVariantXml)) {
						// sVariantXml = this.XMLUtils._removeCustomCodeValueFromXML(sVariantXml);

						MessageBox.error("Copy of test case with custom code is not supported in START V2 yet");
						this.onCopyCancel();
						return;

					}*/
				this.oCopyPayload = oCopyPayload;
				if (sTransportPackage !== "$TMP") {
					// We need a transport number in this case
					sMode = "copy";
					this._getTransportReq();
					return;
				}
				this._doCopy(oCopyPayload);

			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		_getTransportReq: function () {
			var testObject = {
				"ObjectName": this.sTestcaseName,
				"ObjectVersion": this.sTestcaseVersion,
				"ObjectType": "",
				"TRKORR": ""
			};
			if (!this._oSTARTTRKorrPickerController) {
				this._oSTARTTRKorrPickerController = new STARTTRKorrPicker(testObject);
			}
			if (!this._oSTARTTRKorrPickerDialog) {
				this._oSTARTTRKorrPickerDialog = sap.ui.fragment("startv2appli.fragment.STARTTRKorrPicker", "XML", this._oSTARTTRKorrPickerController);
				this._oSTARTTRKorrPickerDialog.attachAfterClose("", this.onTRKORReturned, this);
			}

			this._oSTARTTRKorrPickerDialog.open();
		},
		onTRKORReturned: function (oEvent) {
			var origin = oEvent.getParameter("origin");
			if (!origin) {
				if (sMode === "copy" && this.oCopyDialog) {
					this.oCopyDialog.setBusy(false);
				} else if (sMode === "edit" && that.oView) {
					that.oView.setBusy(false);
				} else if (sMode === "copy_version" && that._oInfoDialogVersion) {
					that._oInfoDialogVersion.setBusy(false);
				}
				oEvent.getSource().destroy();
				this._oSTARTTRKorrPickerController = null;
				this._oSTARTTRKorrPickerDialog = null;
				return;
			}
			var oModelforTRpicker = this._oSTARTTRKorrPickerController.oModelforTRpicker;
			var trkorr = "";
			var sServiceUrl, oTestcaseData, oActivityModel;
			var mode = oModelforTRpicker.getProperty("/mode");
			switch (mode) {
			case "PickOwnMode":
				trkorr = oModelforTRpicker.getProperty("/TRKORR/value");
				if (trkorr) {
					/*if (!Utils.isBase64Encoded(trkorr)) {
						trkorr = btoa(trkorr);
					}*/
					if (this.oCopyPayload && sMode === "copy") {
						this.oCopyPayload.TransportReq = trkorr;
						this._doCopy(this.oCopyPayload);
					} else if (this.oEditPayload && sMode === "edit") {
						sServiceUrl = this.oEditPayload.sServiceUrl;
						oTestcaseData = this.oEditPayload.oTestcaseData;
						oActivityModel = this.oEditPayload.oActivityModel;
						oTestcaseData.TransportReq = trkorr;
						this._doSave(sServiceUrl, oTestcaseData, oActivityModel);
					} else if (this.oCopyPayloadVersion && sMode === "copy_version") {
						this.oCopyPayloadVersion.TransportReq = trkorr;
						this._doCopyVersion(this.oCopyPayloadVersion);
					}
				}
				break;
			case "NewReqMode":
				var trkorrdescr = oModelforTRpicker.getProperty("/TRKORRDescr/value");
				if (!trkorrdescr) {
					trkorrdescr = "START2";
				}
				if (trkorrdescr) {
					trkorrdescr = "NTR" + trkorrdescr;
					trkorrdescr = Utils.replaceAll(trkorrdescr, " ", "_");
					if (this.oCopyPayload && sMode === "copy") {
						this.oCopyPayload.TransportReq = trkorrdescr;
						this._doCopy(this.oCopyPayload);
					} else if (this.oEditPayload && sMode === "edit") {
						sServiceUrl = this.oEditPayload.sServiceUrl;
						oTestcaseData = this.oEditPayload.oTestcaseData;
						oActivityModel = this.oEditPayload.oActivityModel;
						oTestcaseData.TransportReq = trkorrdescr;
						this._doSave(sServiceUrl, oTestcaseData, oActivityModel);
					} else if (this.oCopyPayloadVersion && sMode === "copy_version") {
						this.oCopyPayloadVersion.TransportReq = trkorrdescr;
						this._doCopyVersion(this.oCopyPayloadVersion);
					}
				}
				break;
			default:
				if (sMode === "copy" && this.oCopyDialog) {
					this.oCopyDialog.setBusy(false);
				} else if (sMode === "edit" && that.oView) {
					that.oView.setBusy(false);
				} else if (sMode === "copy_version" && that._oInfoDialogVersion) {
					that._oInfoDialogVersion.setBusy(false);
				}
				break;
			}
			oEvent.getSource().destroy();
			this._oSTARTTRKorrPickerController = null;
			this._oSTARTTRKorrPickerDialog = null;
		},
		_doCopy: function (oCopyPayload) {
			var sVariantXml = this.oTestcaseDetailsModel.getProperty("/variantXml");
			var sTestcaseIdOld, sTestcaseUidOld;
			var oCustomCodeCopy = {};
			if (this.XMLUtils.hasCustomCode(sVariantXml)) {
				if (this.mCustomCodeMap.size === 0) {
					MessageBox.error("Test case corrupted. Cannot perform copy operation");
					this.onCopyCancel();
					return;
				}
				sTestcaseIdOld = this.mCustomCodeMap.entries().next().value[1].TestcaseId;
				sTestcaseUidOld = this.mCustomCodeMap.entries().next().value[1].TestcaseUid;
				oCustomCodeCopy.TestcaseIdOld = sTestcaseIdOld;
				oCustomCodeCopy.TestcaseUidOld = sTestcaseUidOld;
				var sUrl = "/Test_CaseSet";
				this.ODataHelper.callOData(this.getOwnerComponent().getModel(), sUrl, "POST", {}, oCopyPayload)
					.then(function (oData) {
						oCustomCodeCopy.TestcaseId = oData.VariantId;
						oCustomCodeCopy.TestcaseUid = oData.TestcaseId;
						oCustomCodeCopy.UiTechnology = oData.UiTechnology;
						oCustomCodeCopy.CopyTcFlag = true;
						oCustomCodeCopy.Version = oData.Version;
						oCustomCodeCopy.TestcaseName = oData.TestcaseName;
						/*	var sTransportPkg = oData.TransportPkg;
							var sTransportReq = oData.TransportReq;
							var iCuscodes = that.aCustomCodeArray.length;*/

						that.getOwnerComponent().getModel().create("/CustomStepsSet", oCustomCodeCopy, {
							success: function (Data, oResponse) {
								/*	x = atob(that.oTestcaseDetailsModel.getProperty("/variantXml"));
									     //	var sMethodIdString = JSON.parse(Data.MethodIdString.slice(1, Data.MethodIdString.lastIndexOf('"')));
											var sMethodIdString = JSON.parse(Data.MethodIdString);*/
								that.onCopyCancel();
								var bReplace = sap.ui.Device.system.phone;
								that.getRouter().navTo("detail", {
									tcname: oCopyPayload.TestcaseName,
									version: oCopyPayload.Version
								}, bReplace);
								that.oEventBus.publish("startv2appli.controller.Master", "onNavAfterSave", "true");
								sap.m.MessageToast.show("Test case copied successfully");
							}
						});

					}).catch(function (oError) {
						//that.onCopyCancel();
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						MessageBox.error(sResponseMessage);
						that.oCopyDialog.setBusy(false);
					});
			} else {

				var sUrl = "/Test_CaseSet";
				this.ODataHelper.callOData(this.getOwnerComponent().getModel(), sUrl, "POST", {}, oCopyPayload)
					.then(function (oData) {
						that.onCopyCancel();
						var bReplace = sap.ui.Device.system.phone;
						that.getRouter().navTo("detail", {
							tcname: oCopyPayload.TestcaseName,
							version: oCopyPayload.Version
						}, bReplace);
						that.oEventBus.publish("startv2appli.controller.Master", "onNavAfterSave", "true");
						sap.m.MessageToast.show("Test case copied successfully");
					}).catch(function (oError) {
						//that.onCopyCancel();
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						MessageBox.error(sResponseMessage);
						that.oCopyDialog.setBusy(false);
					});
			}
		},
		onCopyCancel: function (oEvent) {
			this.oCopyDialog.setBusy(false);
			this.clearModel(this.oTestcaseDetailsModel, "copyToName", "testCopyDescription", "softwareComponentCopy", "releaseCopy",
				"SpLevelCopy");
			/*this.clearModel(this.oTestcaseDetailsModel, "testCopyDescription");
			this.clearModel(this.oTestcaseDetailsModel, "softwareComponentCopy");
			this.clearModel(this.oTestcaseDetailsModel, "releaseCopy");
			this.clearModel(this.oTestcaseDetailsModel, "SpLevelCopy");*/
			this.oTestcaseDetailsModel.setProperty("/sPackageCopy", "$TMP");
			this.oTestcaseDetailsModel.setProperty("/testcaseVersionCopy", this.oTestcaseDetailsModel.getProperty("/testcaseVersion"));
			this.oCopyDialog.close();
			this.oCopyDialog.destroy();
			this.oCopyDialog = null;
		},
		onDelete: function (oEvent) {
			//	var that = this;
			var splitapp = this.getOwnerComponent()._oSplitApp;
			if (!this.oTestcaseData) {
				MessageBox.error("Nothing to delete!");
				return;
			}
			MessageBox.confirm("Do you want to delete the test case created by " + that.oTestcaseData.CreatedBy + "?", {
				title: "Delete Testcase",
				onClose: function (oAction) {
					that.oView.setBusy(true);
					if (oAction === MessageBox.Action.OK) {
						var masterPage = splitapp.getMasterPages()[0];
						var sTestcaseName = that.oTestcaseDetailsModel.getProperty("/testcaseName");
						var sTestcaseVersion = that.oTestcaseDetailsModel.getProperty("/testcaseVersion");
						var sDeleteUrl = "/Test_CaseSet(TestcaseName='" + sTestcaseName + "',Version='" + sTestcaseVersion + "')";
						that.ODataHelper.callOData(that.getOwnerComponent().getModel(), sDeleteUrl, "DELETE")
							.then(function (oData) {
								that.oView.setBusy(false);
								var oMasterSearchField = masterPage.byId("masterSearchField");
								if (oMasterSearchField) {
									oMasterSearchField.setValue("");
								}
								that.oEventBus.publish("startv2appli.controller.Master", "onNavAfterSave", "true");
								sap.m.MessageToast.show("Test case Deleted successfully");
							})
							.catch(function (oError) {
								that.oView.setBusy(false);
								var sResponseMessage = that.Utils.getErrorMessage(oError);
								MessageBox.error(sResponseMessage);
							});
					} else {
						that.oView.setBusy(false);
					}
				}
			});
		},
		onAddOther: function (oEvent) {
			var oButton;
			var sEventId;
			var aSelectedRows;
			try {
				sEventId = oEvent.getSource().getId();
				aSelectedRows = this.oEditTable.getSelectedContexts();
				if (aSelectedRows.length === 0) {
					MessageBox.alert("Please select a row to copy the steps to.", {
						title: "Invalid Selection"
					});
				} else if (aSelectedRows.length > 1) {
					MessageBox.alert("Please select only one row to copy the steps to.", {
						title: "Invalid Selection"
					});
				} else {
					oButton = oEvent.getSource();
					if (!this._copyStepActionSheet) {
						this._copyStepActionSheet = sap.ui.xmlfragment("startv2appli.fragment.CopyStepInsertion", this);
					}
					this._copyStepActionSheet.openBy(oButton);
				}
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		onCopySteps: function (oEvent) {
			var sEventId;
			var aSelectedRows;

			try {
				sEventId = oEvent.getSource().getId();
				aSelectedRows = this.oEditTable.getSelectedContexts();
				var sPath = aSelectedRows[0].getPath();
				this.iStepNo = sPath.substring(sPath.lastIndexOf("/") + 1);
				if (sEventId.indexOf("Below") !== -1) {
					++this.iStepNo;
				}
				if (!this._inpHelpDialog) {
					this._inpHelpDialog = sap.ui.xmlfragment("valueHelper", "startv2appli.fragment.CopySteps", this);
					this.getView().addDependent(this._inpHelpDialog);
				}
				this._inpHelpDialog.open();
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},

		handleValueListItemClick: function (oEvent) {
			var that = this;
			that.oStepData = {};
			var sUrl = "/Test_CaseSet(TestcaseName='" + oEvent.getSource().getProperty("title") + "',Version='" + oEvent.getSource().getProperty(
				"description") + "')";
			this.ODataHelper.callOData(that.getOwnerComponent().getModel(), sUrl, "GET")
				.then(function (oData) {
					var _oJSONModel = new JSONModel();
					_oJSONModel.setSizeLimit(9999);
					try {
						that.oStepData = that.XMLUtils.parseTCXML(decodeURIComponent(atob(oData.VariantXml)));
					} catch (ex) {
						that.oStepData = that.XMLUtils.parseTCXML(atob(oData.VariantXml));
					}
					_oJSONModel.setData({
						results: that.oStepData.testStepsModel
					});
					that._inpHelpDialog.setModel(_oJSONModel, "inphelp2");
					sap.ui.core.Fragment.byId("valueHelper", "navCon").to("valueHelper--p2");
				}).catch(function (oError) {
					var sResponseMessage = that.Utils.getErrorMessage(oError);
					sap.m.MessageToast.show(sResponseMessage);
				});
		},
		handleValueHelpDialogNavBack: function () {
			var navigateBackPage = sap.ui.core.Fragment.byId("valueHelper", "navCon");
			if (navigateBackPage !== undefined) {
				navigateBackPage.back();
			}

		},
		handleValueHelpDialogClose: function () {
			sap.ui.core.Fragment.byId("valueHelper", "tcSearch").setValue("");
			this._inpHelpDialog.close();
			this._inpHelpDialog.destroy();
			this._inpHelpDialog = null;

		},
		onTCSearch: function (oEvent) {
			var sSearchValue = oEvent.getSource().getValue();
			var oFilter, aFilters = [];
			var oBinding = sap.ui.core.Fragment.byId("valueHelper", "List").getBinding("items");
			// var oBinding = sap.ui.getCore().byId("valueHelper--List").getBinding("items");
			if (sSearchValue) {
				sSearchValue = "*" + sSearchValue.toUpperCase().trim() + "*";
				oFilter = new sap.ui.model.Filter("TestcaseName", sap.ui.model.FilterOperator.EQ, sSearchValue);
				aFilters.push(oFilter);
			}
			oBinding.filter(aFilters);
		},

		addSteps: function (oEvent) {
			var aSelectedRows;
			var oActivityModel;
			var aStepsArray;
			var copyStepsTableItems = sap.ui.core.Fragment.byId("valueHelper", "copyStepsTable").getAggregation("items");

			// Custom code steps cannot be copied
			for (var j = 0; j < that.oStepData.testStepsModel.length; j++) {
				if (that.oStepData.testStepsModel[j].stepType === "USER_EXIT" && copyStepsTableItems[j].getSelected() === true) {
					sap.m.MessageBox.alert("Actions containing custom code cannot be copied. Modify your selection.", {
						title: "Alert",
						onClose: null,
						styleClass: "",
						initialFocus: null,
						textDirection: sap.ui.core.TextDirection.Inherit
					});
					return;
				}
			}

			try {
				oActivityModel = this.oEditTable.getModel("activityListModelEdit");
				aStepsArray = oActivityModel.getProperty("/activity");
				var oCopyTable = sap.ui.core.Fragment.byId("valueHelper", "copyStepsTable");
				aSelectedRows = oCopyTable.getSelectedContexts();
				if (aSelectedRows.length === 0) {
					MessageBox.alert("Please select atleast a row to copy.", {
						title: "Invalid Selection"
					});
					return;
				}
				for (var i = 0; i < aSelectedRows.length; i++) {
					aStepsArray.splice(parseInt(this.iStepNo, 10) + i, 0, aSelectedRows[i].getObject());
				}
				for (i = 0; i < aStepsArray.length; i++) {
					// var aCustomCodeEditArray = that.aCustomCodeEditArray;
					// var iCustomCodeLength = aCustomCodeEditArray.length;
					if (aStepsArray[i].stepType === "USER_EXIT") {
						// Change the step number in custom code array as well
						that.mCustomCodeEditMap.get(aStepsArray[i].name).StepNo = i;
						that.mCustomCodeEditMap.get(aStepsArray[i].name).modified = true;
						/*for (var j = 0; j < iCustomCodeLength; ++j) {
							if (aCustomCodeEditArray[j].StepNo + 1 === i) {
								aCustomCodeEditArray[j].StepNo++;
								aCustomCodeEditArray[j].modified = true;
								break;
							}
						}*/
					}
					aStepsArray[i].Step_No = i + 1;
				}
				this.handleValueHelpDialogClose();
				sap.m.MessageToast.show("Copied successfully");
				oActivityModel.setProperty("/activity", aStepsArray);
				// Update table title with actions count
				this.updateActionsCount(aStepsArray.length);
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		onAddManualStepInsertion: function (oEvent) {
			var oButton;
			var sEventId;
			var aSelectedRows;
			try {
				sEventId = oEvent.getSource().getId();
				aSelectedRows = this.oEditTable.getSelectedContexts();
				if (aSelectedRows.length === 0) {
					MessageBox.alert("Please select a row to add manual steps.", {
						title: "Invalid Selection"
					});
				} else if (aSelectedRows.length > 1) {
					MessageBox.alert("Please select only one row to add manual steps.", {
						title: "Invalid Selection"
					});
				} else {
					oButton = oEvent.getSource();
					if (!this._addManualStepActionSheet) {
						this._addManualStepActionSheet = sap.ui.xmlfragment("startv2appli.fragment.AddManualStepInsertion", this);
					}
					this._addManualStepActionSheet.openBy(oButton);
				}
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		onAddManualStepDialog: function (oEvent) {
			var sEventId;
			var aSelectedRows;
			var sPath;
			try {
				sEventId = oEvent.getSource().getId();
				aSelectedRows = this.oEditTable.getSelectedContexts();
				sPath = aSelectedRows[0].getPath();
				this.iStepNo = sPath.substring(sPath.lastIndexOf("/") + 1);
				if (sEventId.indexOf("Below") !== -1) {
					++this.iStepNo;
				}
				this.onManualStepDialog("new");
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},

		onManualStepDialog: function (isNew) {
			if (isNew.toLowerCase() === "addandnew") {
				++this.iStepNo;
				var oManualStep = new JSONModel(jQuery.extend(true, {}, this.getView().getModel("manualSteps").getData()));
				oManualStep.setProperty("/value", "");
				oManualStep.setProperty("/ID", "");
				oManualStep.setProperty("/label", "");
				oManualStep.setProperty("/xpath", "");
				oManualStep.setProperty("/importParameter", "");
				oManualStep.setProperty("/exportParameter", "");
				oManualStep.setProperty("/check", "");
				this.getView().setModel(oManualStep, "manualSteps");
			} else if (isNew.toLowerCase() === "new") {
				if (!this.manualStepDialog) {
					this.manualStepDialog = sap.ui.xmlfragment("startv2appli.fragment.AddManualStep", this);
					this.getView().addDependent(this.manualStepDialog);
					this.manualStepDialog.open();
					var oManualStepsModel = new JSONModel({
						"stepDisplayType": "",
						"Step_No": "",
						"Step_Description": "",
						"name": "",
						"nearby": "",
						"value": "",
						"optionalStep": "",
						"importParameter": "",
						"timestamp": "",
						"toggleFeature": "",
						"comment": "",
						"toggleState": "",
						"UICheck": "Visible",
						"exportParameter": "",
						"ID": "",
						"label": "",
						"stepType": "",
						"perfOn": "",
						"formula": "equals",
						"objectRepository": "",
						"xpath": "",
						"nodeKey": "",
						"action": "Click",
						"check": "",
						"checkParameter": "",
						"formulaName": "",
						"changeable": "",
						"isInSAP": "",
						"isTable": "",
						"UITech": "",
						"techObj": "",
						"serviceName": "",
						"entitySetName": "",
						"property1": "",
						"property2": "",
						"property3": "",
						"filter1": "",
						"filter2": "",
						"isNewTab": "",
						"tabNumber": "1"
					});
					this.getView().setModel(oManualStepsModel, "manualSteps");
				}
			}
		},

		onNewTabManualStep: function (oEvent) {
			this.getView().getModel("manualSteps").setProperty("/isNewTab", oEvent.getParameter("selected"));
		},

		onAddManualSteps: function (oEvent) {
			var oActivityModel;
			var aStepsArray;
			var oManualStep;
			var sUiTech;
			var exportParam;
			var oTestcaseDetailsModel;
			var sId;
			var sLabel;
			var sXpath;
			var valueCheck;
			var importParam;
			oTestcaseDetailsModel = this.oTestcaseDetailsModel;
			// oManualStep = this.getView().getModel("manualSteps");
			oManualStep = new JSONModel(jQuery.extend(true, {}, this.getView().getModel("manualSteps").getData()));
			var action = oManualStep.getProperty("/action");
			oActivityModel = this.oEditTable.getModel("activityListModelEdit");
			aStepsArray = oActivityModel.getProperty("/activity");
			exportParam = oManualStep.getProperty("/exportParameter");
			sId = oManualStep.getProperty("/ID");
			sLabel = oManualStep.getProperty("/label");
			sXpath = oManualStep.getProperty("/xpath");
			var sIdButton = oEvent.getParameter("id");
			if (sId === "" && sLabel === "" && sXpath === "") {
				MessageBox.alert("Please enter either the Id, Label or Xpath.", {
					title: "Invalid Entry"
				});
				return;
			}
			if (exportParam !== "") {
				for (var l = 0; l < aStepsArray.length; l++) {
					if (exportParam === aStepsArray[l].exportParameter) {
						MessageBox.alert("The Export Paramter is already present in the test case. Please provide a new Export Parameter.", {
							title: "Parameter Already Exists"
						});
						return;
					}
				}
			}
			var tabNumberRegex = /^[\d]+$/gi;
			if (oManualStep.getProperty("/isNewTab") && !tabNumberRegex.test(oManualStep.getProperty("/tabNumber"))) {
				MessageBox.alert(this.resourceBundle.getText("YMSG_INVALID_TAB_NUMBER"), {
					title: this.resourceBundle.getText("XTIT_INVALID_TAB")
				});
				return;
			}
			oManualStep.setProperty("/stepType", "CustomControl");
			switch (action.toUpperCase()) {
			case "CLICK":
				oManualStep.setProperty("/stepDisplayType", "Manual Step-Click");
				oManualStep.setProperty("/UICheck", "");
				oManualStep.setProperty("/formula", "");
				oManualStep.setProperty("/exportParameter", "");
				oManualStep.setProperty("/importParameter", "");
				oManualStep.setProperty("/value", "");
				oManualStep.setProperty("/stepType", "CustomControlClick");
				break;
			case "FIELD":
				oManualStep.setProperty("/stepDisplayType", "Manual Step-Input");
				oManualStep.setProperty("/UICheck", "");
				oManualStep.setProperty("/formula", "");
				oManualStep.setProperty("/exportParameter", "");
				oManualStep.setProperty("/stepType", "CustomControlInput");
				break;
			case "HOVER":
				oManualStep.setProperty("/action", "FIELD");
				oManualStep.setProperty("/stepDisplayType", "Manual Step-Hover");
				oManualStep.setProperty("/UICheck", "");
				oManualStep.setProperty("/formula", "");
				oManualStep.setProperty("/importParameter", "");
				oManualStep.setProperty("/stepType", "CustomControlHover");
				break;
			case "READ":
				oManualStep.setProperty("/action", "FIELD");
				oManualStep.setProperty("/stepDisplayType", "Manual Step-Read");
				oManualStep.setProperty("/UICheck", "");
				oManualStep.setProperty("/formula", "");
				oManualStep.setProperty("/importParameter", "");
				oManualStep.setProperty("/stepType", "CustomControlExport");
				break;
			case "VCHECK":
				oManualStep.setProperty("/action", "FIELD");
				valueCheck = oManualStep.getProperty("/value");
				oManualStep.setProperty("/check", valueCheck);
				oManualStep.setProperty("/stepDisplayType", "Manual Step-Check");
				oManualStep.setProperty("/UICheck", "");
				oManualStep.setProperty("/stepType", "CustomControlCheck");
				oManualStep.setProperty("/exportParameter", "");
				oManualStep.setProperty("/importParameter", "");
				break;
			case "UICHECK":
				oManualStep.setProperty("/action", "FIELD");
				valueCheck = oManualStep.getProperty("/UICheck");
				oManualStep.setProperty("/check", valueCheck);
				oManualStep.setProperty("/value", valueCheck);
				oManualStep.setProperty("/UICheck", "X");
				oManualStep.setProperty("/stepDisplayType", "Manual Step-UI Check");
				oManualStep.setProperty("/formula", "");
				oManualStep.setProperty("/stepType", "CustomControlUICheck");
				oManualStep.setProperty("/exportParameter", "");
				oManualStep.setProperty("/importParameter", "");
				break;
			case "ENTER":
				oManualStep.setProperty("/stepDisplayType", "Manual Step-Key Press");
				oManualStep.setProperty("/UICheck", "");
				oManualStep.setProperty("/formula", "");
				oManualStep.setProperty("/exportParameter", "");
				oManualStep.setProperty("/importParameter", "");
				oManualStep.setProperty("/action", "CLICK");
				oManualStep.setProperty("/stepType", "CustomEnter");
				oManualStep.setProperty("/value", "");
				break;
			}
			sUiTech = oTestcaseDetailsModel.getProperty("/uiTech");
			oManualStep.setProperty("/UITech", sUiTech);
			var tabNumber = "1";
			if (oManualStep.getProperty("/isNewTab") && oManualStep.getProperty("/tabNumber")) {
				tabNumber = oManualStep.getProperty("/tabNumber");
			}
			if (sUiTech === "06") {
				oManualStep.setProperty("/nearby", "Previous: &~&;Next: &~&");
				oManualStep.setProperty("/objectRepository", "ClassName: ;TagName: ;MouseEvent: LeftClick;FrameHierarchy: ;newWindow: " +
					tabNumber + ";lsdata: ");
			} else if (sUiTech === "07") {
				oManualStep.setProperty("/nearby", "{\"NEXT\":\"\",\"PREVIOUS\":\"\"}");
				oManualStep.setProperty("/objectRepository", "{\"TAGNAME\":\"\",\"TITLE\":\"\",\"CLASSNAME\":\"\",\"AREAFRAMENAME\":\"\"}");
			} else {
				oManualStep.setProperty("/nearby", "Previous: &~&;Next: &~&");
				oManualStep.setProperty("/objectRepository",
					"ClassName: ;TagName: ;MouseEvent: LeftClick;FrameHierarchy: topwindow;nearByIndex: 1;newWindow: " + tabNumber);
			}
			var key = oManualStep.getProperty("/formula");
			switch (key.toUpperCase()) {
			case "EQUALS":
				oManualStep.setProperty("/formulaName", "$CHECK[Equals]");
				oManualStep.setProperty("/formula", "$CHECK[Equals]");
				break;
			case "NOTEQUALS":
				oManualStep.setProperty("/formulaName", "$CHECK[Not Equals]");
				oManualStep.setProperty("/formula", "$CHECK[Not Equals]");
				break;
			case "CONTAINS":
				oManualStep.setProperty("/formulaName", "$CHECK[Contains]");
				oManualStep.setProperty("/formula", "$CHECK[Contains]");
				break;
			case "NOTCONTAINS":
				oManualStep.setProperty("/formulaName", "$CHECK[Not Contains]");
				oManualStep.setProperty("/formula", "$CHECK[Not Contains]");
				break;
			case "ISEMPTY":
				oManualStep.setProperty("/formulaName", "$CHECK[Is Empty]");
				oManualStep.setProperty("/formula", "$CHECK[Is Empty]");
				break;
			case "NOTEMPTY":
				oManualStep.setProperty("/formulaName", "$CHECK[Is Not Empty]");
				oManualStep.setProperty("/formula", "$CHECK[Is Not Empty]");
				break;
			}
			exportParam = oManualStep.getProperty("/exportParameter");
			importParam = oManualStep.getProperty("/importParameter");
			importParam = importParam.replace(/\s+/g, "_");
			exportParam = exportParam.replace(/\s+/g, "_");
			oManualStep.setProperty("/exportParameter", exportParam);
			oManualStep.setProperty("/importParameter", importParam);
			try {
				for (var i = 0; i < 1; i++) {
					aStepsArray.splice(parseInt(this.iStepNo, 10) + i, 0, oManualStep.getData());
				}
				for (i = 0; i < aStepsArray.length; i++) {
					// Increment step number in custom code array as well if required
					// var aCustomCodeEditArray = that.aCustomCodeEditArray;
					// var iCustomCodeLength = aCustomCodeEditArray.length;
					if (aStepsArray[i].stepType === "USER_EXIT") {
						// Change the step number in custom code array as well
						that.mCustomCodeEditMap.get(aStepsArray[i].name).StepNo = i;
						that.mCustomCodeEditMap.get(aStepsArray[i].name).modified = true;
						/*for (var j = 0; j < iCustomCodeLength; ++j) {
							if (aCustomCodeEditArray[j].StepNo + 1 === i) {
								aCustomCodeEditArray[j].StepNo++;
								aCustomCodeEditArray[j].modified = true;
								break;
							}
						}*/
					}
					aStepsArray[i].Step_No = i + 1;
				}
				oActivityModel.setProperty("/activity", aStepsArray);
				// Update table title with actions count
				this.updateActionsCount(aStepsArray.length);
				if (sIdButton.toUpperCase().indexOf("ADDANDNEW") !== -1) {
					if (this.manualStepDialog) {
						//calling the function to add next step
						this.onManualStepDialog("addandnew");
					}
				} else {
					this.onCancelAddManual();
				}
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		onCancelAddManual: function (oEvent) {
			this.manualStepDialog.close();
			this.manualStepDialog.destroy();
			this.manualStepDialog = null;
			this.getView().setModel(null, "manualSteps");
			// this.oEditTable.removeSelections();
		},
		onActionChange: function (oEvent) {
			var oManualStepsModel = new JSONModel({
				"stepDisplayType": "",
				"Step_No": "",
				"Step_Description": "",
				"name": "",
				"nearby": "",
				"value": "",
				"optionalStep": "",
				"importParameter": "",
				"timestamp": "",
				"toggleFeature": "",
				"comment": "",
				"toggleState": "",
				"UICheck": "Visible",
				"exportParameter": "",
				"ID": "",
				"label": "",
				"stepType": "",
				"perfOn": "",
				"formula": "equals",
				"objectRepository": "",
				"xpath": "",
				"nodeKey": "",
				"action": "Click",
				"check": "",
				"checkParameter": "",
				"formulaName": "",
				"changeable": "",
				"isInSAP": "",
				"isTable": "",
				"UITech": "",
				"techObj": "",
				"serviceName": "",
				"entitySetName": "",
				"property1": "",
				"property2": "",
				"property3": "",
				"filter1": "",
				"filter2": ""
			});
			var sAction = oEvent.getSource().getProperty("selectedKey");
			oManualStepsModel.setProperty("/action", sAction);
			this.getView().setModel(oManualStepsModel, "manualSteps");
		},
		onAddStepsRecInsert: function (oEvent) {
			var oButton;
			var sEventId;
			var aSelectedRows;
			try {
				sEventId = oEvent.getSource().getId();
				oButton = oEvent.getSource();
				aSelectedRows = this.oEditTable.getSelectedContexts();
				that.oView.setBusy(true);
				if (aSelectedRows.length === 0) {
					MessageBox.alert("Please select a row to add the steps.", {
						title: "Invalid Selection"
					});
					that.oView.setBusy(false);
				} else if (aSelectedRows.length > 1) {
					MessageBox.alert("Please select only one row to add the steps.", {
						title: "Invalid Selection"
					});
					that.oView.setBusy(false);
				} else {
					this.oModel.setUseBatch(false);
					this.oModel.read("/ServerStatusCheckSet(Status='X')", {
						success: function (oData, response) {
							if (oData.Status.toLowerCase() === "f") {
								// Server is not up and running
								// Show error and exit
								that.oModel.setUseBatch(true);
								that.oView.setBusy(false);
								MessageBox.error(
									new sap.m.FormattedText({
										htmlText: "START 2.0 service is not up and running. Please follow the installation process mentioned in the <a href='https://wiki.wdf.sap.corp/wiki/display/STARTtool/START+Installation'>START 2.0 Wiki</a>."
									})
								);
							} else if (oData.Status.toLowerCase() === "t") {
								// Server is up and running
								// Proceed
								that.oDetailPage.getModel("jarVersionModel").setProperty("/Installedversion", oData.Installedversion);
								that.oModel.setUseBatch(true);
								that.oView.setBusy(false);
								if (!that._addStepRecActionSheet) {
									that._addStepRecActionSheet = sap.ui.xmlfragment("startv2appli.fragment.AddStepRecording", that);
								}
								that._addStepRecActionSheet.openBy(oButton);
							}
						},
						error: function (oError) {
							that.oView.setBusy(false);
							jQuery.sap.log.error(oError);
						}
					});
				}
			} catch (e) {
				that.oView.setBusy(false);
				jQuery.sap.log.error(e.message);
			}
		},
		onEdit: function (oEvent) {
			var sOriginalXml;
			var oStepData;
			var testCaseId = this.oTestcaseData.TestcaseId;
			var lockMessage = "";
			var oActivityModelEdit = this.oEditTable.getModel("activityListModelEdit");
			//this.oversionmngtModelEdit = this.oEditTable.getModel("VersionManagementModel");
			this.oEditTable.removeSelections();

			this.versionDataDetails();
			this.versmngtView = that.versmngtdata;
			//this.oversionmngtEditflag = true;
			oActivityModelEdit.setProperty("/versionEdit", "true");
			var editLockUrl = "/LockSet(TestcaseId='" + testCaseId + "')";
			if (this.oView) {
				this.oView.setBusyIndicatorDelay(0);
				this.oView.setBusy(true);
			}
			var oEditLockData = {
				"TestcaseId": testCaseId
			};
			that.getOwnerComponent().getModel().create("/LockSet", oEditLockData, {
				async: true,
				success: function (oData, oResponse) {
					try {
						that.oView.setBusy(false);
						//that.oIconTabBar.setSelectedKey("Steps");
						sTestcaseDescription = that.oTestcaseDetailsModel.getProperty("/testcaseDescription");
						sSystemData = that.oTestcaseDetailsModel.getProperty("/systemData");
						sTargetSystem = that.oTestcaseDetailsModel.getProperty("/targetSystem");
						sUserTarget = that.oTestcaseDetailsModel.getProperty("/userTarget");
						sOriginalXml = that.oTestcaseDetailsModel.getProperty("/variantXml");
						if (sOriginalXml) {
							try {
								oStepData = that.XMLUtils.parseTCXML(decodeURIComponent(atob(sOriginalXml)));
							} catch (e1) {
								oStepData = that.XMLUtils.parseTCXML(atob(sOriginalXml));
							}
						} else {
							oStepData = {
								testData: {},
								testStepsModel: []
							};
						}
						sTestcaseUrlEdit = oStepData.testData.completeUrl;
						if (!oStepData.testStepsModel || oStepData.testStepsModel.length === 0) {
							MessageBox.error("No Steps in test case!");
							return;
						}
						that.oViewModel.setProperty("/mode", "edit");
						that.oViewModel.setProperty("/oldRec", "true");
						if (that.oIconTabBar.getSelectedKey() === "Logs" || that.oIconTabBar.getSelectedKey() === "Analytics") {
							that.oIconTabBar.setSelectedKey("Steps");
						}
					} catch (e) {
						that.oView.setBusy(false);
						jQuery.sap.log.error(e.message);
					}
				},
				error: function (oError) {
					that.oView.setBusy(false);
					lockMessage = that.Utils.getErrorMessage(oError);
					MessageBox.error(lockMessage, {
						title: "Testcase Locked"
					});
					return;
				}
			});
		},
		onUploadXML: function () {
			if (!this.oUploadDialog) {
				this.oUploadDialog = sap.ui.xmlfragment(this.getView().getId(),
					"startv2appli.fragment.UploadXML",
					this
				);
			}
			if (!this.oUploadDialog.isOpen()) {
				this.oUploadDialog.open();
			}
		},
		handleXMLUploadPress: function (oEvent) {
			that.oView.setBusy(true);
			try {
				var oFileUploader = this.getView().byId("manualXMLUploader");
				var domRef = oFileUploader.getFocusDomRef();
				var file = domRef.files[0];
				if (!file) {
					MessageBox.alert("Please select an XML File to Upload.", {
						title: "No XML Uploaded"
					});
					that.oView.setBusy(false);
					return;
				}
				var reader = new FileReader();
				reader.onload = function (e) {
					var XmlData = e.target.result;
					if (XmlData) {
						var xmlStepData = that.XMLUtils.parseTCXML(XmlData);
						if (xmlStepData) {
							var xmlStepsArray = jQuery.extend(true, [], xmlStepData.testStepsModel);
							var xmlEditModel = that.oEditTable.getModel("activityListModelEdit");
							xmlEditModel.setProperty("/activity", xmlStepsArray);
							that.destroyUploadDialog();
							MessageToast.show("Actions fetched from the XML successfully.");
						} else {
							that.destroyUploadDialog();
							MessageBox.error("Invalid XML uploaded.");
						}
					} else {
						that.destroyUploadDialog();
						MessageBox.error("Invalid XML uploaded.");
					}
					that.oView.setBusy(false);
				};
				reader.readAsText(file);
			} catch (e) {
				that.destroyUploadDialog();
				MessageBox.error("Error while uploading.");
				that.oView.setBusy(false);
			}
		},
		destroyUploadDialog: function () {
			if (this.oUploadDialog) {
				this.oUploadDialog.destroy();
				this.oUploadDialog = null;
			}
		},
		onSave: function (oEvent) {
			var oTable = this.getView().byId("editversiondataTable");
			var versionmngtEdit;
			var versionmngtView;
			var versionmngtIsSame = true;
			if (oTable.getModel("VersionManagementModel") !== undefined) {
				var Tabledata = Object.keys(oTable.getModel("VersionManagementModel").getData().results).map(function (e) {
					return oTable.getModel("VersionManagementModel").getData().results[e];
				});
				versionmngtEdit = that.getView().byId("editversiondataTable").getModel("VersionManagementModel").getData().results;
				versionmngtView = this.versmngtView;
				versionmngtIsSame = (versionmngtEdit.length === versionmngtView.length) && versionmngtEdit.every(function (element, index) {
					return JSON.stringify(element) === JSON.stringify(versionmngtView[index]);
				});
				/*	var checkParameters = this.checkForDuplicateEmptyVersionData(Tabledata);
					if (checkParameters === -1) {
						sap.m.MessageBox.error(this.resourceBundle.getText("MSG_EMPTY_VER_PARAMETER"), {
							onClose: null,
							styleClass: "",
							initialFocus: null,
							textDirection: sap.ui.core.TextDirection.Inherit
						});
						return;
					} else if (checkParameters === 1) {
						sap.m.MessageBox.error(this.resourceBundle.getText("MSG_DUP_VER_PARAMETERS"), {
							onClose: null,
							styleClass: "",
							initialFocus: null,
							textDirection: sap.ui.core.TextDirection.Inherit
						});
						return;
					} else {
						this.versiondataHandleSave();
					}*/
			}
			var oTestcaseData, oActivityModel, oStepsArray, oStepData, oActivityModelEdit, oActivityModelView;
			var sXMLString, sUiTech, sTestcaseName, sTestcaseVersion, sServiceUrl, sTestcaseUrl, sCustomCodeTcId;
			var aTestcaseUrlParams, aCustomCodeSteps;
			var sOriginalXml, sTestcaseId;
			var aActivityStepsEdit, aActivityStepsView;
			var oActivityStepsView;
			var oTestcaseDetailsModel, oAdditionalDetailsModel;
			var sSystemDataEdit, sTargetSystemEdit, sTestcaseDescriptionEdit,
				sSoftwareComponent, sRelease, sTransportPackage, sUserTargetEdit,
				sTransportPackageEdited, sTransportRequest;
			var bCustomCodeSaveEnabled = true,
				bCustomCodeChanged = false;
			oTestcaseDetailsModel = that.oTestcaseDetailsModel;
			oAdditionalDetailsModel = that.oAdditionalDetailsModel;
			sSystemDataEdit = oTestcaseDetailsModel.getProperty("/systemData");
			sTargetSystemEdit = oTestcaseDetailsModel.getProperty("/targetSystem");
			sUserTargetEdit = oTestcaseDetailsModel.getProperty("/userTarget");
			sTestcaseDescriptionEdit = oTestcaseDetailsModel.getProperty("/testcaseDescription");
			sSoftwareComponent = oTestcaseDetailsModel.getProperty("/SoftwareCompone");
			sRelease = oTestcaseDetailsModel.getProperty("/SysRelease");
			sTransportPackage = this.oTestcaseDetailsModel.getProperty("/sPackage");
			sTransportRequest = this.oTestcaseData.TransportReq;

			//this.versiondataHandleSave();

			if (oAdditionalDetailsModel) {
				sTransportPackageEdited = oAdditionalDetailsModel.getProperty("/transportPackage");
			} else {
				sTransportPackageEdited = sTransportPackage;
			}
			oActivityModelEdit = that.oEditTable.getModel("activityListModelEdit");
			//set the import/export variables to upper case
			oActivityModelEdit.setProperty("/activity", this.Utils.setImpExpToUpperCase(oActivityModelEdit.getProperty("/activity")));
			oActivityModelView = that.oViewTable.getModel("activityListModel");
			aActivityStepsEdit = oActivityModelEdit.getProperty("/activity");
			//aActivityStepsEdit = this.Utils.setImpExpToUpperCase(aActivityStepsEdit);
			oActivityStepsView = oActivityModelView.getProperty("/activity");
			aActivityStepsView = jQuery.map(oActivityStepsView, function (value, index) {
				return [value];
			});
			if (!Utils.isLengthOfImpExpValid(aActivityStepsEdit)) {
				sap.m.MessageBox.error("Length of Import/Export Parameter can not be more than 30 characters.");
				that.oView.setBusy(false);
				return;
			}
			if (Utils.checkForDuplicateExport(aActivityStepsEdit)) {
				sap.m.MessageBox.error("Test script contains more than one export parameter with same name.");
				that.oView.setBusy(false);
				return;
			}
			if (Utils.checkForInvalidImport(aActivityStepsEdit).status) {
				sap.m.MessageBox.error("Special characters are not allowed in Import parameter field at step " + Utils.checkForInvalidImport(
					aActivityStepsEdit).stepno + ".");
				that.oView.setBusy(false);
				return;
			}
			if (Utils.checkForInvalidExport(aActivityStepsEdit).status) {
				sap.m.MessageBox.error("Special characters are not allowed in Export parameter field at step " + Utils.checkForInvalidExport(
					aActivityStepsEdit).stepno + ".");
				that.oView.setBusy(false);
				return;
			}
			if (Utils.checkForInvalidComment(aActivityStepsEdit).status) {
				sap.m.MessageBox.error("Double quotes are not valid in Comment field at step " + Utils.checkForInvalidComment(aActivityStepsEdit).stepno +
					".");
				that.oView.setBusy(false);
				return;
			}

			var splitApp = that.getView().getParent().getParent();
			var masterPage = splitApp.getMasterPages()[0];
			var userPerfModel = masterPage.getModel("userPrefModel");
			var languageSettings = userPerfModel.getProperty("/LanguageTest");
			if (languageSettings.toUpperCase() === "X") {
				var jsonObject = {};
				var flag = 0;
				jsonObject.TestplanName = "sap-language";
				jsonObject.urlvalue = "EN";
				var aUrlParams = this.oTestcaseDetailsModel.getProperty("/urlParam") === null || this.oTestcaseDetailsModel.getProperty(
					"/urlParam") === undefined ? "" : this.oTestcaseDetailsModel.getProperty("/urlParam");
				var oLATValidSettings = this.oTestcaseDetailsModel.getProperty("/validLanguageDetails") === null || this.oTestcaseDetailsModel.getProperty(
					"/validLanguageDetails") === undefined ? "" : this.oTestcaseDetailsModel.getProperty("/validLanguageDetails");
				if (oLATValidSettings) {
					if (aUrlParams.constructor === Array && aUrlParams.length > 0) {
						for (var i = 0; i < aUrlParams.length; i++) {
							if (aUrlParams[i].TestplanName.toLowerCase() === "sap-language" && aUrlParams[i].urlvalue.toLowerCase() === "en") {
								flag = 1;
								break;
							}
						}
						if (flag === 0) {
							aUrlParams.push(jsonObject);
						}
					} else {
						aUrlParams = [];
						aUrlParams.push(jsonObject);
					}
					oTestcaseDetailsModel.setProperty("/urlParam", aUrlParams);
					this._stepData = JSON.parse(JSON.stringify(aUrlParams));
				}
			}

			sOriginalXml = that.oTestcaseDetailsModel.getProperty("/variantXml");
			if (sOriginalXml) {
				try {
					oStepData = that.XMLUtils.parseTCXML(decodeURIComponent(atob(sOriginalXml)));
				} catch (e1) {
					oStepData = that.XMLUtils.parseTCXML(atob(sOriginalXml));
				}
			} else {
				oStepData = {
					testData: {},
					testStepsModel: []
				};
			}
			sTestcaseUrl = that.oTestcaseDetailsModel.getProperty("/urlVal");
			if (sTestcaseUrl === undefined || sTestcaseUrl === "") {
				sTestcaseUrl = sTestcaseUrlEdit;
			}
			var sUrlParamEditArr = oTestcaseDetailsModel.getProperty("/urlParam");
			var sUrlParamEdit = "";
			var sUrlParams = "";
			var aUrlParams = oStepData.testData.finalParameter;
			jQuery.each(aUrlParams, function (iIndex, oParameter) {
				var sParamName = oParameter.TestplanName === undefined ? "" : oParameter.TestplanName;
				var sParamValue = oParameter.urlvalue === undefined ? "" : oParameter.urlvalue;
				sUrlParams = sUrlParams.concat(sParamName).concat("=").concat(sParamValue);
				if (iIndex < aUrlParams.length - 1) {
					sUrlParams = sUrlParams.concat("&");
				}
			});
			// Check if the custom code has been modified
			// No means to short circuit the forEach loop
			// used forEach method to maintain compatibility with IE
			that.mCustomCodeEditMap.forEach(function (oCustomCode, sKey, mMap) {
				if (oCustomCode.modified) {
					bCustomCodeChanged = true;
				}
			});
			/*jQuery.each(that.mCustomCodeEditMap, function(sKey, oCustomCode) {
				if (oCustomCode.modified) {
					bCustomCodeChanged = true;
					return false;
				}
			});*/
			/*jQuery.each(that.aCustomCodeEditArray, function(iArrIndex, oCustomCode) {
				if (oCustomCode.modified) {
					bCustomCodeChanged = true;
					return false;
				}
			});*/

			if (sUrlParamEditArr !== undefined || sUrlParamEditArr !== "") {
				jQuery.each(sUrlParamEditArr, function (iIndex, oParameter) {
					var sParamName = oParameter.TestplanName === undefined ? "" : oParameter.TestplanName;
					var sParamValue = oParameter.urlvalue === undefined ? "" : oParameter.urlvalue;
					sUrlParamEdit = sUrlParamEdit.concat(sParamName).concat("=").concat(sParamValue);
					if (iIndex < sUrlParamEditArr.length - 1) {
						sUrlParamEdit = sUrlParamEdit.concat("&");
					}
				});
			}
			if (sUrlParamEditArr === undefined || sUrlParamEditArr === "") {
				sUrlParamEdit = sUrlParams;
			}

			var bIsSame = (aActivityStepsEdit.length === aActivityStepsView.length) && aActivityStepsEdit.every(function (element, index) {
				return JSON.stringify(element) === JSON.stringify(aActivityStepsView[index]);
			});
			/*var versionmngtIsSame = (versionmngtEdit.length === versionmngtView.length) && versionmngtEdit.every(function(element, index) {
				return JSON.stringify(element) === JSON.stringify(versionmngtView[index]);
			});*/
			var bIsSameDetails = ((sSystemDataEdit === sSystemData) && (sTargetSystemEdit === sTargetSystem) && (sTestcaseDescriptionEdit ===
				sTestcaseDescription) && (sTestcaseUrlEdit === sTestcaseUrl) && (sUrlParamEdit === sUrlParams) && (sUserTargetEdit ===
				sUserTarget) && (createdsoftcomp === sSoftwareComponent) && (createdrelease === sRelease) && (sTransportPackage ===
				sTransportPackageEdited));

			var bIsSameVariantsData = this._checkIsSameDataVariants();

			var saveData = function () {
				that.oAdditionalDetailsModel = null;
				that.oView.setBusy(true);
				sTestcaseId = that.oTestcaseData.TestcaseId;
				sCustomCodeTcId = that.oTestcaseData.customCodeTcId;
				oActivityModel = that.oEditTable.getModel("activityListModelEdit");
				oStepsArray = oActivityModel.getProperty("/activity");
				// Post the custom code to the Custom Code DB
				if (bCustomCodeSaveEnabled) {
					that.getOwnerComponent().getModel().setDeferredGroups(["PostCustomCode"]);
					that.mCustomCodeEditMap.forEach(function (oCustomCode, sKey, mMap) {
						if (oCustomCode && oCustomCode.modified) {
							delete oCustomCode.modified;
							if (oCustomCode.Flag === "R") {
								var sMethodId = oCustomCode.MethodId;
								var sCCUiTech = oCustomCode.UiTechnology;
								that.getOwnerComponent().getModel().update("/CustomStepsSet(TestcaseUid='" + sTestcaseId + "',TestcaseId='" +
									sCustomCodeTcId +
									"',MethodId='" + sMethodId + "',UiTechnology='" + sCCUiTech + "')",
									oCustomCode, {
										groupId: "PostCustomCode"
									});
							} else if (oCustomCode.Flag === "D") {
								oCustomCode.Flag = "";
								that.getOwnerComponent().getModel().remove("/CustomStepsSet(TestcaseUid='" + sTestcaseId +
									"',TestcaseId='',MethodId='" + oCustomCode.MethodId + "',UiTechnology='')", {
										groupId: "PostCustomCode"
									});
								that.mCustomCodeEditMap.delete(oCustomCode.MethodId);
							} else {
								that.getOwnerComponent().getModel().create("/CustomStepsSet", oCustomCode, {
									groupId: "PostCustomCode"
								});
							}
						}
					});
					/*jQuery.each(that.mCustomCodeEditMap, function(sKey, oCustomCode) {
						if (oCustomCode && oCustomCode.modified) {
							delete oCustomCode.modified;
							if (oCustomCode.Flag === "R") {
								var sMethodId = oCustomCode.MethodId;
								var sCCUiTech = oCustomCode.UiTechnology;
								that.getOwnerComponent().getModel().update("/CustomStepsSet(TestcaseUid='" + sTestcaseId + "',TestcaseId='" +
									sCustomCodeTcId +
									"',MethodId='" + sMethodId + "',UiTechnology='" + sCCUiTech + "')",
									oCustomCode, {
										groupId: "PostCustomCode"
									});
							} else if (oCustomCode.Flag === "D") {
								oCustomCode.Flag = "";
								that.getOwnerComponent().getModel().remove("/CustomStepsSet(TestcaseUid='" + sTestcaseId +
									"',TestcaseId='',MethodId='',UiTechnology='')", {
										groupId: "PostCustomCode"
									});
								that.mCustomCodeEditMap.delete(oCustomCode.MethodId);
							} else {
								that.getOwnerComponent().getModel().create("/CustomStepsSet", oCustomCode, {
									groupId: "PostCustomCode"
								});
							}
						}
					});*/
					/*jQuery.each(that.aCustomCodeEditArray, function(iArrIndex, oCustomCode) {
						if (oCustomCode && oCustomCode.modified) {
							delete oCustomCode.modified;
							if (oCustomCode.Flag === "R") {
								var sMethodId = oCustomCode.MethodId;
								var sCCUiTech = oCustomCode.UiTechnology;
								that.getOwnerComponent().getModel().update("/CustomStepsSet(TestcaseUid='" + sTestcaseId + "',TestcaseId='" +
									sCustomCodeTcId +
									"',MethodId='" + sMethodId + "',UiTechnology='" + sCCUiTech + "')",
									oCustomCode, {
										groupId: "PostCustomCode"
									});
							} else if (oCustomCode.Flag === "D") {
								oCustomCode.Flag = "";
								that.getOwnerComponent().getModel().remove("/CustomStepsSet(TestcaseUid='" + sTestcaseId +
									"',TestcaseId='',MethodId='',UiTechnology='')", {
										groupId: "PostCustomCode"
									});
								that.aCustomCodeEditArray.splice(iArrIndex, 1);
							} else {
								that.getOwnerComponent().getModel().create("/CustomStepsSet", oCustomCode, {
									groupId: "PostCustomCode"
								});
							}
						}
					});*/
				}
				// This is required since the custom code is not saved in the test case DB but in a different DB
				// Only the GUID of the custom code is required in the Linear XML
				oStepsArray = that._removeCustomCodeValue(oStepsArray);
				sOriginalXml = that.oTestcaseDetailsModel.getProperty("/variantXml");
				if (sOriginalXml) {
					try {
						oStepData = that.XMLUtils.parseTCXML(decodeURIComponent(atob(sOriginalXml)));
					} catch (e1) {
						oStepData = that.XMLUtils.parseTCXML(atob(sOriginalXml));
					}
				} else {
					oStepData = {
						testData: {},
						testStepsModel: []
					};
				}
				if (that.oTestcaseDetailsModel.getProperty("/urlParam") === "" || that.oTestcaseDetailsModel.getProperty("/urlParam") ===
					undefined) {
					aTestcaseUrlParams = oStepData.testData.finalParameter;
				} else {
					aTestcaseUrlParams = that.oTestcaseDetailsModel.getProperty("/urlParam");
				}
				that.oTestcaseDetailsModel.setProperty("/urlParam", "");
				sUiTech = that.oTestcaseData.UiTechnology;
				var semanticobj = oStepData.testData.semanticObject;
				if (!semanticobj) {
					semanticobj = "";
				}
				sXMLString = btoa(encodeURIComponent(that.XMLUtils.formXML(oStepsArray, sTestcaseUrl, aTestcaseUrlParams, sUiTech, semanticobj)));
				//	sUiTech = that.XMLUtils.findUitech(oStepsArray);
				/*	if (!sUiTech) {
						sUiTech = sUiTechnology ;
					}*/
				sTestcaseName = that.oTestcaseDetailsModel.getProperty("/testcaseName");
				sTestcaseVersion = that.oTestcaseDetailsModel.getProperty("/testcaseVersion");

				//variant data
				var sVariantData;
				var oVariantDataModel = that.oVariantsEditTable.getModel().getProperty("/");
				var checkNames = that._checkNamesVariants(oVariantDataModel);
				if (checkNames === false) {
					if (that.doubleNamesVariants === undefined) {
						sap.m.MessageBox.error(that.resourceBundle.getText("XMSG_SAVE_EMPTY_VARIANT"));

					} else {
						sap.m.MessageBox.error(that.resourceBundle.getText("XMSG_SAVE_DOUBLE_VARIANT", that.doubleNamesVariants.toUpperCase()));
						that.doubleNamesVariants = undefined;
					}
					that.oView.setBusy(false);
					return;
				} else {
					var aVariantDataSent = jQuery.extend(true, [], oVariantDataModel.rows);
					sVariantData = JSON.stringify(aVariantDataSent);
				}

				sServiceUrl = "/Test_CaseSet(TestcaseName='" + sTestcaseName + "',Version='" + sTestcaseVersion + "')";
				oTestcaseData = {
					"TestcaseId": sTestcaseId,
					"TestcaseName": sTestcaseName,
					"Version": sTestcaseVersion,
					"Description": that.oTestcaseDetailsModel.getProperty("/testcaseDescription"),
					"SoftwareCompone": sSoftwareComponent,
					"SysRelease": sRelease,
					"UiTechnology": sUiTech,
					"VariantXml": sXMLString,
					"Sdc": that.oTestcaseDetailsModel.getProperty("/systemData"),
					"TgtSystem": that.oTestcaseDetailsModel.getProperty("/targetSystem"),
					"TransportPkg": sTransportPackageEdited,
					"TransportReq": sTransportRequest,
					"UserTarget": that.oTestcaseDetailsModel.getProperty("/userTarget"),
					"testdatavar": sVariantData
				};
				that.oEditPayload = {};
				that.oEditPayload.sServiceUrl = sServiceUrl;
				that.oEditPayload.oTestcaseData = oTestcaseData;
				that.oEditPayload.oActivityModel = oActivityModel;
				if (sTransportPackageEdited !== "$TMP" && !sTransportRequest) {
					// We need a transport number in this case
					sMode = "edit";
					that._getTransportReq();
					return;
				}
				that._doSave(sServiceUrl, oTestcaseData, oActivityModel);
			};

			// Formula validation
			var editTableItems = this.getView().byId("activityListEditTable").getAggregation("items");
			var canContinue = true;
			for (var j = 0; j < editTableItems.length; j++) {
				if (editTableItems[j].getAggregation("cells")[9].getValueState() === "Error") {
					canContinue = false;
					break;
				}
			}
			if (canContinue) {
				// Show master list back if hidden earlier
				var splitApp = this.getView().getParent().getParent();
				if (splitApp) {
					splitApp.setMode("ShowHideMode");
					if (this.getView().byId("AdditionalColumnsEdit").getPressed()) {
						// Hide additional columns
						this.getView().byId("AdditionalColumnsEdit").firePress();
					}
				}
				if (bIsSame && bIsSameDetails && !bCustomCodeChanged && versionmngtIsSame && bIsSameVariantsData) {
					MessageToast.show("No changes were made in the test case");
					that.oEditTable.removeSelections();
					that.getView().byId("editversiondataTable").clearSelection();
					//this.relevanceChangeflag = false;
					var oModel = new JSONModel();
					var aStepsArray = jQuery.extend(true, [], oActivityModelView.getProperty("/activity"));
					oModel.setProperty("/activity", aStepsArray);
					// Update table title with actions count
					that.updateActionsCount(aStepsArray.length);
					that.oViewModel.setProperty("/mode", "view");
					that.oViewTable.setModel(oModel, "activityListModel");
					//Removing the lock
					var testCaseId = that.oTestcaseData.TestcaseId;
					that.Utils.deleteEditLock(that.getOwnerComponent(), testCaseId);
				} else {
					//this.relevanceChangeflag = false;
					saveData();
				}
			} else {
				MessageBox.alert(this.resourceBundle.getText("MSG_CONFIRM_SAVE"), {
					title: this.resourceBundle.getText("XTIT_NO_DATA_LOSS"),
					onClose: null,
					styleClass: "",
					initialFocus: null,
					textDirection: sap.ui.core.TextDirection.Inherit
				});
			}
		},

		_doSave: function (sServiceUrl, oTestcaseData, oActivityModel) {
			var checkParameters;
			var oTable = this.getView().byId("editversiondataTable");
			if (oTable.getModel("VersionManagementModel") !== undefined) {
				var Tabledata = Object.keys(oTable.getModel("VersionManagementModel").getData().results).map(function (e) {
					return oTable.getModel("VersionManagementModel").getData().results[e];
				});
			}
			that.ODataHelper.callOData(that.getOwnerComponent().getModel(), sServiceUrl, "PUT", {}, oTestcaseData)
				.then(function (oData) {
					that.oEditTable.removeSelections();
					that.getView().byId("editversiondataTable").clearSelection();
					var oModel = new JSONModel();
					that.oView.setBusy(false);
					//that.oViewModel.setProperty("/mode", "view");
					that.oViewTable.setModel(oModel, "activityListModel");
					that.oTestcaseData.Sdc = oTestcaseData.Sdc;
					that.oTestcaseData.TgtSystem = oTestcaseData.TgtSystem;
					that.oTestcaseData.UserTarget = oTestcaseData.UserTarget;
					that.oTestcaseData.VariantXml = oTestcaseData.VariantXml;
					var oStepData = {};
					if (oTestcaseData.VariantXml) {
						try {
							oStepData = that.XMLUtils.parseTCXML(decodeURIComponent(atob(oTestcaseData.VariantXml)));
						} catch (e1) {
							oStepData = that.XMLUtils.parseTCXML(atob(oTestcaseData.VariantXml));
						}
					} else {
						oStepData = {
							testData: {},
							testStepsModel: []
						};
					}
					var aStepsArray = jQuery.extend(true, [], oStepData.testStepsModel);
					oModel.setProperty("/activity", aStepsArray);
					// Update table title with actions count
					that.updateActionsCount(aStepsArray.length);
					if (that.oEditTable) {
						var aStepsArrayEdit = jQuery.extend(true, [], oStepData.testStepsModel);
						var oEditModel = new JSONModel({
							activity: aStepsArrayEdit
						});
						that.oEditTable.setModel(oEditModel, "activityListModelEdit");
					}
					//Setting the updated xml to use the url parameters updated in it
					that.getView().getModel("testcaseDetailsModel").setProperty("/variantXml", that.oTestcaseData.VariantXml);
					//that.oView.setBusy(false);
					if (Tabledata) {
						checkParameters = that.checkForDuplicateEmptyVersionData(Tabledata);
						if (checkParameters === -1) {
							sap.m.MessageBox.error(that.resourceBundle.getText("MSG_EMPTY_VER_PARAMETER"), {
								onClose: null,
								styleClass: "",
								initialFocus: null,
								textDirection: sap.ui.core.TextDirection.Inherit
							});
							return;
						} else if (checkParameters === 1) {
							sap.m.MessageBox.error(that.resourceBundle.getText("MSG_DUP_VER_PARAMETERS"), {
								onClose: null,
								styleClass: "",
								initialFocus: null,
								textDirection: sap.ui.core.TextDirection.Inherit
							});
							return;
						} else {
							that.versiondataHandleSave();
						}
					}
					sap.m.MessageToast.show("Saved successfully");
					var testCaseId = that.oTestcaseData.TestcaseId;
					that.Utils.deleteEditLock(that.getOwnerComponent(), testCaseId);

					//Setting updated data to variants view table
					that.ODataHelper.callOData(that.getOwnerComponent().getModel(), sServiceUrl, "GET")
						.then(function (oData1) {
							var aVariantData = JSON.parse(oData1.testdatavar);

							//updating the variants binding in both View and Edit tables
							that._bindVariantsViewTable(that.oVariantsViewTable, aVariantData);
							that._bindVariantsEditTable(that.oVariantsEditTable, aVariantData);

							that.oVariantsEditTable.removeSelections();
							that.oViewModel.setProperty("/mode", "view");
							that.oView.setBusy(false);

						}).catch(function (oError) {
							that.oVariantsEditTable.removeSelections();
							var sResponseMessage = that.Utils.getErrorMessage(oError);
							sap.m.MessageBox.error(sResponseMessage);
							that.oView.setBusy(false);
							jQuery.sap.log.error(sResponseMessage);
							//Removing the lock
							that.deleteEditLock(testCaseId);
						});

					that.getOwnerComponent().getModel().submitChanges({
						groupId: "PostCustomCode",
						success: function (oCCData) {
							// Make a deep copy of custom code array
							// that.aCustomCodeArray = jQuery.extend(true, [], that.aCustomCodeEditArray);
							that.mCustomCodeMap = new Map(that.mCustomCodeEditMap);
							//Removing the lock
							//that.Utils.deleteEditLock(that.getOwnerComponent(), testCaseId);
							// jQuery.sap.log.info(oData);
						},
						error: function (oError) {
							//Removing the lock
							//that.Utils.deleteEditLock(that.getOwnerComponent(), testCaseId);
							// jQuery.sap.log.error(oError);
						}
					});

				})
				.catch(function (oError) {
					that.oEditTable.removeSelections();
					that.getView().byId("editversiondataTable").clearSelection();
					var sResponseMessage = that.Utils.getErrorMessage(oError);
					sap.m.MessageBox.error(sResponseMessage);
					that.oView.setBusy(false);
					jQuery.sap.log.error(sResponseMessage);
					//Removing the lock
					var testCaseId = that.oTestcaseData.TestcaseId;
					that.Utils.deleteEditLock(that.getOwnerComponent(), testCaseId);
				});

		},

		checkForDuplicateEmptyVersionData: function (data) {
			var exportArrayComp = new Set();
			var exportArrayRel = new Set();
			var exportArraySp = new Set();

			for (var i = 0; i < data.length; i++) {
				if ((data[i].Component.trim() === "") || (data[i].Release.trim() === "")) {
					return -1;
				}

				var valueComp = data[i].Component;
				var valueRel = data[i].Release;
				var valueSp = data[i].SpLevel;

				if (exportArrayComp.has(valueComp) && exportArrayRel.has(valueRel) && exportArraySp.has(valueSp)) {
					return 1;
				} else {
					exportArrayComp.add(valueComp);
					exportArrayRel.add(valueRel);
					exportArraySp.add(valueSp);
				}
			}
			return 0;
		},
		onEditCancel: function (oEvent) {
			var oActivityModel, oActivityModelEdit;
			//this.oversionmngtEditflag = false;
			//this.relevanceChangeflag = false;
			var oActivityModelEdit;
			var oActivityModelView;
			var aActivityStepsEdit;
			var aActivityStepsView;
			var oActivityStepsView;
			var oTestcaseDetailsModel, oAdditionalDetailsModel;
			var sSystemDataEdit;
			var sTargetSystemEdit;
			var sTestcaseDescriptionEdit;
			var sTransportPackage, sTransportPackageEdited;
			var sOriginalXml;
			var oStepData;
			var sTestcaseUrl;
			oTestcaseDetailsModel = that.oTestcaseDetailsModel;
			oAdditionalDetailsModel = this.oAdditionalDetailsModel;

			sSystemDataEdit = oTestcaseDetailsModel.getProperty("/systemData");
			sTargetSystemEdit = oTestcaseDetailsModel.getProperty("/targetSystem");
			//			sTestcaseDescriptionEdit = oTestcaseDetailsModel.getProperty("/testcaseDescription");
			sTransportPackage = this.oTestcaseDetailsModel.getProperty("/sPackage");

			if (oAdditionalDetailsModel) {
				sTransportPackageEdited = oAdditionalDetailsModel.getProperty("/transportPackage");
			} else {
				sTransportPackageEdited = sTransportPackage;
			}
			if (this.versionmngtchange) {
				aActivityStepsEdit = this.versionmangtdata;
				oActivityStepsView = this.versionmangtdata;
				aActivityStepsView = jQuery.map(oActivityStepsView, function (value, index) {
					return [value];
				});
			} else {
				oActivityModelEdit = that.oEditTable.getModel("activityListModelEdit");
				oActivityModelView = that.oViewTable.getModel("activityListModel");
				aActivityStepsEdit = oActivityModelEdit.getProperty("/activity");
				oActivityStepsView = oActivityModelView.getProperty("/activity");
				aActivityStepsView = jQuery.map(oActivityStepsView, function (value, index) {
					return [value];
				});
			}
			sOriginalXml = that.oTestcaseDetailsModel.getProperty("/variantXml");
			if (sOriginalXml) {
				try {
					oStepData = that.XMLUtils.parseTCXML(decodeURIComponent(atob(sOriginalXml)));
				} catch (e1) {
					oStepData = that.XMLUtils.parseTCXML(atob(sOriginalXml));
				}
			} else {
				oStepData = {
					testData: {},
					testStepsModel: []
				};
			}
			sTestcaseUrl = that.oTestcaseDetailsModel.getProperty("/urlVal");
			var bCustomCodeChanged = false;
			// Check if the custom code has been modified
			that.mCustomCodeEditMap.forEach(function (oCustomCode, sKey, mMap) {
				if (oCustomCode.modified) {
					bCustomCodeChanged = true;
				}
			});
			/*jQuery.each(that.mCustomCodeEditMap, function(sKey, oCustomCode) {
				if (oCustomCode.modified) {
					bCustomCodeChanged = true;
					return false;
				}
			});*/
			/*jQuery.each(that.aCustomCodeEditArray, function(iArrIndex, oCustomCode) {
				if (oCustomCode.modified) {
					bCustomCodeChanged = true;
					return false;
				}
			});*/

			var bIsSame = (aActivityStepsEdit.length === aActivityStepsView.length) && aActivityStepsEdit.every(function (element, index) {
				return JSON.stringify(element) === JSON.stringify(aActivityStepsView[index]);
			});
			var bIsSameDetails = ((sSystemDataEdit === sSystemData) && (sTargetSystemEdit === sTargetSystem) && (sTestcaseDescriptionEdit ===
				sTestcaseDescription) && (sTestcaseUrlEdit === sTestcaseUrl) && (sTransportPackage === sTransportPackageEdited));

			var bIsSameVariantsData = this._checkIsSameDataVariants();

			if (bIsSame && bIsSameDetails && !bCustomCodeChanged && bIsSameVariantsData) {
				MessageBox.alert("No changes were made in the test case.", {
					title: "No Changes"
				});
				var oModel = new JSONModel();
				var aStepsArray = jQuery.extend(true, [], oActivityModelView.getProperty("/activity"));
				oModel.setProperty("/activity", aStepsArray);
				// Update table title with actions count
				that.updateActionsCount(aStepsArray.length);
				that.oViewModel.setProperty("/mode", "view");
				that.oViewTable.setModel(oModel, "activityListModel");
				that.oEditTable.removeSelections();
				that.getView().byId("editversiondataTable").clearSelection();
				return;
			}
			try {
				// Take the references here to replace the data with the original one
				oActivityModel = that.oViewTable.getModel("activityListModel");
				oActivityModelEdit = that.oEditTable.getModel("activityListModelEdit");
				MessageBox.confirm("Unsaved changes will be lost. Continue?", {
					title: "Cancel",
					onClose: function (oAction) {
						if (oAction === MessageBox.Action.OK) {
							this.versionmngtchange = false;
							//that.oEditTable.removeSelections();
							that.versionDataDetails();
							//that.getView().setBusy("false");
							// Show master list back if hidden earlier
							var splitApp = that.getView().getParent().getParent();
							if (splitApp) {
								splitApp.setMode("ShowHideMode");
								if (that.getView().byId("AdditionalColumnsEdit").getPressed()) {
									// Hide additional columns
									that.getView().byId("AdditionalColumnsEdit").firePress();
								}
							}
							oTestcaseDetailsModel.setProperty("/testcaseDescription", sTestcaseDescription);
							// Take a deep copy here
							var aViewStepsArray = jQuery.extend(true, [], oActivityModel.getProperty("/activity"));
							// that.aCustomCodeEditArray = jQuery.extend(true, [], that.aCustomCodeArray);
							that.mCustomCodeEditMap = new Map(that.mCustomCodeMap);
							oActivityModelEdit.setProperty("/activity", aViewStepsArray);
							// Update table title with actions count
							that.updateActionsCount(aViewStepsArray.length);
							that.oViewModel.setProperty("/mode", "view");
							that.oAdditionalDetailsModel = null;
							that._stepData = null;
							that.oEditTable.removeSelections();
							that.getView().byId("editversiondataTable").clearSelection();

							//setting edit data back to view data in variants table
							var oVariantsViewData = that.oVariantsViewTable.getModel().getProperty("/");
							var oVariantsEditData = jQuery.extend(true, [], oVariantsViewData);
							that.oVariantsEditTable.getModel().setProperty("/", oVariantsEditData);
							that._updateVariantsCount(oVariantsViewData.rows.length);
							that.oVariantsEditTable.removeSelections();

							//Removing the lock
							var testCaseId = that.oTestcaseData.TestcaseId;
							that.Utils.deleteEditLock(that.getOwnerComponent(), testCaseId);
						}
					}
				});
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		_removeCustomCodeValue: function (aStepsArray) {
			if (!aStepsArray) {
				return [];
			}
			jQuery.each(aStepsArray, function (iIndex, oStep) {
				if (oStep.stepType === "USER_EXIT") {
					oStep.value = "";
				}
			});
			return aStepsArray;
		},
		handleIconTabBarSelect: function (oEvent) {
			if (this.oIconTabBar.getSelectedKey() === "VersionData") {
				this.versionDataDetails();
			} else if (this.oIconTabBar.getSelectedKey() === "Logs" || this.oIconTabBar.getSelectedKey() === "Analytics") {
				this.getAnalyticsAndLogURL();
			}
		},

		setLogsBusyStatus: function (status) {
			that.getView().byId("performanceAnalytics").setBusy(status);
			that.getView().byId("allExecutionsAnalytics").setBusy(status);
			that.getView().byId("logHistoryTable").setBusy(status);
			that.oView.byId("logTableDetails").setBusy(status);
			that.oView.byId("displayLastLogDetails").setBusy(status);
		},
		displayLogDetails: function () {

			var sAuditLogURL;
			var oFilters = [];
			try {
				that.setLogsBusyStatus(true);
				that.oLastLogModel = new JSONModel();
				var oEmptyModel = new JSONModel({});
				that.getView().byId("performanceAnalytics").setModel(oEmptyModel);
				that.getView().byId("allExecutionsAnalytics").setModel(oEmptyModel);
				that.getView().byId("logHistoryTable").setModel(oEmptyModel);
				that.oDetailPage.setModel(that.oLastLogModel, "logDetailsModel");
				that.getView().byId("consoleLogTable").setModel(oEmptyModel, "logDetailsModel");
				that.oView.byId("logTableDetails").setModel(that.oLastLogModel, "logDetailsModel");
				that.oView.byId("displayLastLogDetails").setModel(that.oLastLogModel, "logDetailsModel");
				that.getView().byId("consoleLogTableDetails").setVisible(false);
				that.getView().byId("abapDumpsPanel").setVisible(false);
				that.updateLogStepsCount(0);
				sAuditLogURL = "/AuditLogSet";
				that.oAdditionalDetailsModel = null;
				var testCaseFilter = new sap.ui.model.Filter("TestcaseName", sap.ui.model.FilterOperator.EQ, this.sTestcaseName);
				var testCaseVersionFilter = new sap.ui.model.Filter("Version", sap.ui.model.FilterOperator.EQ, this.sTestcaseVersion);
				oFilters.push(testCaseFilter);
				oFilters.push(testCaseVersionFilter);
				if (timeFilter !== null) {
					oFilters.push(timeFilter);
				}
				if (userFilter !== null) {
					oFilters.push(userFilter);
				}
				this.ODataHelper.callOData(this.getOwnerComponent().getModel(), sAuditLogURL, "GET", {
						filters: oFilters
					})
					.then(function (oData) {
						that.setLogsBusyStatus(false);
						var jsonModel = new sap.ui.model.json.JSONModel(oData);
						var lastLog = jsonModel.getProperty("/results/0");
						var firstLogEntry, lastLogEntry;
						var firstEntryLogNumber = 0,
							lastEntryLogNumber = 0;
						var sLastLogNumber;
						var logObject;
						var xmlJsonObj;
						var sStatus;
						var parsedLogData;
						var oExecutionStartTime;
						var oLastStep;
						var sAppNotResponding = "Application not responding for 10 mins.";
						var iTimeOutFactor = 10; // Just a factor to consider
						var iTimeExpired = 0;
						var iTotalSteps = 0;
						var fTimeElapsedForExecution = 0.0;
						var fPercentCompleted = 0.0;

						firstLogEntry = oData.results[0];
						if (firstLogEntry) {
							firstEntryLogNumber = Number(firstLogEntry.Lognr);
						}
						lastLogEntry = oData.results.slice(-1)[0];
						if (lastLogEntry) {
							lastEntryLogNumber = Number(lastLogEntry.Lognr);
						}
						if (lastEntryLogNumber > firstEntryLogNumber) {
							lastLog = lastLogEntry;
						} else {
							lastLog = firstLogEntry;
						}

						that.updateAnalyticsLogCount(oData.results.length);

						if (!lastLog) {
							lastLog = {};
							lastLog.Status = "Not Triggered";
							that.oLastLogModel.setProperty("/Status", lastLog.Status);
							that.oLastLogModel.setProperty("/PercentageCompleted", 0.0);
							var jsonModelLog = new sap.ui.model.json.JSONModel();
							that.oView.byId("logHistoryTable").setModel(jsonModelLog, "OldLogsModel");
							that.getView().byId("viewAllScreenshots").setVisible(false);
							return;
						}

						sLastLogNumber = lastLog.Lognr;
						that.ODataHelper.callOData(that.getOwnerComponent().getModel(), sAuditLogURL + "(Lognr='" + sLastLogNumber + "')", "GET")
							.then(function (oLogData) {
								lastLog.AuditLogXml = oLogData.AuditLogXml;
								lastLog.BusinessObjId = oLogData.BusinessObjId;
								parsedLogData = that._parseLastLogXML(lastLog.AuditLogXml);
								xmlJsonObj = parsedLogData.xmlJsonObj;
								logObject = parsedLogData.logObject;
								var sExecFailureReason;
								try {
									sExecFailureReason = xmlJsonObj.START_LOG.DATA.EXECUTION_STATUS["@attributes"].LOG_CATEGORY;
								} catch (e) {
									sExecFailureReason = "";
								}
								if (Utils.isEmptyObject(logObject)) {
									logObject.steps = [];
									var oFailedStepNode = {};
									if (sExecFailureReason === "LOGIN FAILURE") {
										// Specific to login failure case
										oFailedStepNode = Utils.getFailedNode("Login Failure");
										logObject.steps.push(oFailedStepNode);
									} else if (sExecFailureReason === "APPLICATION SERVER ERROR") {
										oFailedStepNode = Utils.getFailedNode("Application server Error");
										logObject.steps.push(oFailedStepNode);
									}
								}

								oExecutionStartTime = lastLog.StartOn;
								/*if (!(Date.now() - oExecutionDate.getTime() > iTimeOutInMinutes * 60 * 1000)) {
									oLastStep = logObject.steps[logObject.steps.length - 1];
									if (oLastStep && oLastStep.type === "APP_ERR" && oLastStep.reason === sAppNotResponding) {
										logObject.steps.splice(-1);
									}
								}*/
								iTotalSteps = that.oViewTable.getModel("activityListModel").getProperty("/activity").length;
								fPercentCompleted = logObject.steps.length / iTotalSteps * 100;
								that.oLastLogModel.setProperty("/PercentageCompleted", fPercentCompleted);
								jQuery.each(logObject.steps, function (iIndex, oStep) {
									fTimeElapsedForExecution += parseFloat(oStep.timeForExecution);
								});
								// iStepsExecuted = oLogData.BusinessObjId === "END" ? logObject.steps.length : parseInt(oLogData.BusinessObjId, 10);
								iTimeExpired = fTimeElapsedForExecution * iTimeOutFactor * 1000; // Wait for atleast this much time
								if (oLogData.BusinessObjId !== "END" && (Date.now() - oExecutionStartTime.getTime() < iTimeExpired)) {
									// If BusinessObjId is 'END', then execution was completed without unexpected termination.
									// If the time expired after start of execution is less than iTimeExpired, remove the last step
									oLastStep = logObject.steps[logObject.steps.length - 1];
									if (oLastStep && oLastStep.type === "APP_ERR" && oLastStep.reason === sAppNotResponding) {
										logObject.steps.splice(-1);
									}
								}
								if (logObject !== undefined) {
									jQuery.each(logObject.steps, function (iIndex, oItem) {
										oItem.screenshot = false;
									});
									that.oLastLogModel.setData(logObject, true);
								} else {
									that.oLastLogModel.setData(null);
								}
								sStatus = lastLog.Status;
								if (lastLog.BusinessObjId && lastLog.BusinessObjId !== "END") {
									sStatus = "In Progress";
								}
								/*if (sStatus === "Passed" && sExecFailureReason) {
									sStatus = "Failed";
								}*/
								that.evaluateLogData(oData, parsedLogData);
								that.oLastLogModel.setProperty("/Lognr", sLastLogNumber);
								that.oLastLogModel.setProperty("/Username", lastLog.Username);
								that.oLastLogModel.setProperty("/ExecutedOn", lastLog.ExecutedOn);
								that.oLastLogModel.setProperty("/Status", sStatus);
								that.oLastLogModel.setProperty("/Language", lastLog.Language);
								that.oLastLogModel.setProperty("/LognrEcatt", lastLog.LognrEcatt);
								that.oLastLogModel.setProperty("/StartOn", lastLog.StartOn);
								that.oLastLogModel.setProperty("/EndOn", lastLog.EndOn);
								that.oLastLogModel.setProperty("/TargetSystem", lastLog.TargetSystem);
								that.oLastLogModel.setProperty("/VariantName", lastLog.VariantName);
								that.oLastLogModel.setProperty("/UserdefLogcat", lastLog.UserdefLogcat);
								that.oLastLogModel.setProperty("/Sdc", xmlJsonObj.START_LOG["@attributes"].SDC);
								that.oLastLogModel.setProperty("/Rfc", xmlJsonObj.START_LOG["@attributes"].TARGET_SYS);
								that.oLastLogModel.setProperty("/Browser", xmlJsonObj.START_LOG["@attributes"].BROWSER);
								that.oLastLogModel.setProperty("/ExeTimestamp", xmlJsonObj.START_LOG["@attributes"].EXEC_TIMESTAMP);
								that.oLastLogModel.setProperty("/Url", xmlJsonObj.START_LOG["@attributes"].URL);
								logurl_additional = xmlJsonObj.START_LOG["@attributes"].URL;
								that.oLastLogModel.setProperty("/Version", xmlJsonObj.START_LOG["@attributes"].VERSION);
								that.oLastLogModel.setProperty("/Intents", xmlJsonObj.START_LOG.DATA.EXECUTION_STATUS["@attributes"].INTENTS);
								that.oLastLogModel.setProperty("/LogCategory", xmlJsonObj.START_LOG.DATA.EXECUTION_STATUS["@attributes"].LOG_CATEGORY);
								that.updateLogStepsCount(that.oLastLogModel.getData().steps.length);

								if (lastLog.ExecutedFrom === "") {
									lastLog.ExecutedFrom = "1";
								}

								if (that.oIconTabBar.getSelectedKey() === "Logs") {
									var sLogMetadataURL = "/LogMetadataSet(Lognr='" + sLastLogNumber + "')";
									that.ODataHelper.callOData(that.getModel(), sLogMetadataURL, "GET")
										.then(function (oData1) {
											that.oLastLogModel.setProperty("/TotalExecTime", oData1.TotalExecTime);
											that.oLastLogModel.setProperty("/TotExecTimeJava", oData1.TotExecTimeJava);
											that.oLastLogModel.setProperty("/AvgExecTimeJava", oData1.AvgExecTimeJava);
											that.oLastLogModel.setProperty("/TotTimeNetwCalls", oData1.TotTimeNetwCalls);
											that.oLastLogModel.setProperty("/TotTimeLoadingInd", oData1.TotTimeLoadingInd);
											that.oLastLogModel.setProperty("/UserDefinedWaitTime", oData1.UserDefinedWaitTime);
											that.oLastLogModel.setProperty("/ActualExecTime", oData1.ActualExecTime);
											that.oLastLogModel.setProperty("/ActualAvgExecTime", oData1.ActualAvgExecTime);
											that.oLastLogModel.setProperty("/TcExecType", oData1.TcExecType);
											that.oLastLogModel.refresh(true);
										})
										.catch(function (oError) {
											jQuery.sap.log.error("Unable to display additional details for log: " + sLastLogNumber);
										});
								}

								that.oLastLogModel.setProperty("/ExecutedFrom", lastLog.ExecutedFrom);

								that.oLastLogModel.refresh(true);
								var logNumber = that.oLastLogModel.getProperty("/Lognr");
								that.getSnaphots(logNumber);
							})
							.catch(function (oLogError) {
								//	MessageBox.show("Error in Log Service");
								that.showErrorMessage("Could not retrieve logs");
								var sResponseMessage = that.Utils.getErrorMessage(oLogError);
								jQuery.sap.log.error(sResponseMessage);
							});
					})
					.catch(function (oError) {
						that.setLogsBusyStatus(false);
						that.showErrorMessage("Could not retrieve logs");
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						jQuery.sap.log.error(sResponseMessage);
					});
			} catch (ex) {
				jQuery.sap.log.error("Exception occured " + ex.message);
			}

		},
		getSnaphots: function (logNumber) {
			if (this.oIconTabBar.getSelectedKey() === "Logs") {
				var result;
				var Snapshoturl = "/SnapshotsSet";
				var oFilter1 = new sap.ui.model.Filter("Lognr", sap.ui.model.FilterOperator.EQ, logNumber);
				that.ODataHelper.callOData(that.getOwnerComponent().getModel(), Snapshoturl, "GET", {
						filters: [oFilter1]
					}).then(function (oScreenshotData) {
						result = oScreenshotData.results;
						for (var i = 0; i < result.length; i++) {
							var iStepNo = Number(result[i].StepName.split("_")[1]);
							if (iStepNo === 0) {
								// Login failure cases
								++iStepNo;
							}
							if (that.oLastLogModel.getData().steps[iStepNo - 1]) {
								that.oLastLogModel.getData().steps[iStepNo - 1].screenshot = true;
							}
						}
						that.getView().byId("viewAllScreenshots").setVisible(true);
						that.oView.byId("logTableDetails").setModel(that.oLastLogModel, "logDetailsModel");
						that.oLastLogModel.refresh(true);

					})
					.catch(function (oError) {
						that.getView().byId("viewAllScreenshots").setVisible(false);
						jQuery.sap.log.error("No screenshots present in DB for Log number: " + logNumber);
					});
			}

		},

		showErrorMessage: function (message) {
			MessageBox.error(message, {
				title: "Error", // default
				onClose: null, // default
				styleClass: "", // default
				initialFocus: null, // default
				textDirection: sap.ui.core.TextDirection.Inherit // default
			});
		},
		_parseLastLogXML: function (sEncodedXml) {
			var decodedXml;
			var xmlDoc;
			var xmlJsonObj;
			var logObject;
			try {
				try {
					decodedXml = decodeURIComponent(atob(sEncodedXml));
				} catch (e) {
					decodedXml = atob(sEncodedXml);
				}
				xmlDoc = that.XMLUtils.xmlParsing(decodedXml);
				if (xmlDoc) {
					xmlJsonObj = that.XMLUtils.xmlToJson(xmlDoc);
				} else {
					return null;
				}
				logObject = that.XMLUtils.convertXmlObjectToStructuredObject(xmlJsonObj);
				return {
					xmlJsonObj: xmlJsonObj,
					logObject: logObject
				};
			} catch (e) {
				jQuery.sap.log.error("Exception occured while parsing Audit Log XML " + e.message);
			}
		},
		onViewAdditionalItems: function (oEvent) {
			// Hide master list to improve visibility
			var splitApp = this.getView().getParent().getParent();
			if (splitApp && oEvent.getParameter("pressed")) {
				splitApp.setMode("HideMode");
			} else {
				splitApp.setMode("ShowHideMode");
			}

			var bExtendedMode = this.oViewModel.getProperty("/extendedMode");
			this.oViewModel.setProperty("/extendedMode", !bExtendedMode);
		},

		showAutoLoginDialog: function (oEvent) {
			// Add above or below?
			if (oEvent.getSource().getProperty("icon") === "sap-icon://arrow-bottom") {
				_isBelow = true;
			} else {
				_isBelow = false;
			}

			this.oApp.setBusy(true);
			var oStepData;
			var sSdc = this.oTestcaseDetailsModel.getProperty("/systemData");
			var sTarget = this.oTestcaseDetailsModel.getProperty("/targetSystem");
			var userNameUrl = "/TargetSystemSet";
			var sdcFilter = new sap.ui.model.Filter("Sdc", sap.ui.model.FilterOperator.EQ, sSdc);
			var targetSystemFilter = new sap.ui.model.Filter("Testsystem", sap.ui.model.FilterOperator.EQ, sTarget);
			that.oTestcaseDetailsModel.setProperty("/autoLogin", "");

			that.getOwnerComponent().getModel().read(userNameUrl, {
				filters: [sdcFilter, targetSystemFilter],
				async: true,
				success: function (oData, oResponse1) {
					var oModel = new sap.ui.model.json.JSONModel();
					oModel.setData(oData);
					var result = oModel.getProperty("/results");
					var sExecUser;
					if (!result || result.length === 0) {
						sExecUser = "";
					} else {
						sExecUser = result[0].HttpUser;
					}
					that.oTestcaseDetailsModel.setProperty("/execUsername", sExecUser);

					if (!that.oAutoLoginDialog) {
						that.oAutoLoginDialog = sap.ui.xmlfragment("startv2appli.fragment.AutoLoginPrompt", that);
					}
					var sOriginalXml = that.oTestcaseDetailsModel.getProperty("/variantXml");
					if (sOriginalXml) {
						try {
							oStepData = that.XMLUtils.parseTCXML(decodeURIComponent(atob(sOriginalXml)));
						} catch (e1) {
							oStepData = that.XMLUtils.parseTCXML(atob(sOriginalXml));
						}
					}
					var sUrl = oStepData.testData.completeUrl;
					var aUrlParams = oStepData.testData.finalParameter;
					var sUrlParams = "";
					jQuery.each(aUrlParams, function (iIndex, oParameter) {
						var sParamName = oParameter.TestplanName === undefined ? "" : oParameter.TestplanName;
						var sParamValue = oParameter.urlvalue === undefined ? "" : oParameter.urlvalue;
						sUrlParams = sUrlParams.concat(sParamName).concat("=").concat(sParamValue);
						if (iIndex < aUrlParams.length - 1) {
							sUrlParams = sUrlParams.concat("&");
						}
					});
					if (sUrlParams && sUrlParams.length > 0) {
						sUrl = sUrl + "?" + sUrlParams;
					}
					that.oTestcaseDetailsModel.setProperty("/execURL", sUrl);
					that.getOwnerComponent().getModel().read("/UserPreferencesSet('xyz')", {
						success: function (oData1, Response) {
							var sBrowser = oData1.Browser;
							var key;
							if (sBrowser === undefined) {
								sBrowser = "Chrome";
							}
							switch (sBrowser.toLowerCase()) {
							case "iexplorer":
								key = "IE";
								sap.ui.getCore().byId("MessageStrip--MaintainIESettings").setVisible(true);
								break;
							case "firefox":
								key = "Firefox";
								break;
								//case "android-chrome":
								//	key = "Android_Chrome";
								//	break;
							default:
								key = "Chrome";
								break;
							}
							that.oTestcaseDetailsModel.setProperty("/browser", key);
							that.oAutoLoginDialog.setModel(that.oTestcaseDetailsModel, "testcaseDetails");
							that.oAutoLoginDialog.open();
							that.oApp.setBusy(false);
						},
						error: function (error) {
							var sResponseMessage = that.Utils.getErrorMessage(error);
							if (sResponseMessage.indexOf("Resource not found for segment 'UserPreferences'") !== -1) {
								sResponseMessage =
									"As you are a new START user , please set your user preferences from the 'User Preferences' settings and proceed with adding steps.";
							}
							MessageBox.error(sResponseMessage, {
								title: "New START User",
								onClose: null,
								styleClass: "",
								initialFocus: null,
								textDirection: sap.ui.core.TextDirection.Inherit
							});
							that.oApp.setBusy(false);
						}
					});
				},
				error: function (error) {
					that.oApp.setBusy(false);
				}
			});
		},

		onAutoLoginEdit: function (oEvent) {

			var state = oEvent.getSource().getSelected();
			if (state) {
				this.oTestcaseDetailsModel.setProperty("/autoLogin", "X");
			} else {
				this.oTestcaseDetailsModel.setProperty("/autoLogin", "");
			}
		},

		closeAutoLoginDialog: function (oEvent) {
			if (this.oAutoLoginDialog) {
				this.oAutoLoginDialog.close();
				this.oAutoLoginDialog.destroy();
				this.oAutoLoginDialog = null;
			}
		},

		onAddSteps: function (oEvent) {
			this.oApp.setBusy(true);
			var sTcGuid;
			var sAddEventId;
			var iStepNo;
			var aSelectedRows;
			var aStepsArray;
			var sXmlString;
			var oActivityEditModel;
			var sServiceurl;
			var sRecXml;
			var oAddStepPayload;
			var sOriginalXml;
			var sUrl = "";
			var oStepData;
			var aUrlParams;
			var sUrlParams = "";
			var sTestcaseName;
			var sTestcaseVersion;
			var oSaveData = {};

			function pollForRecordingXML(startTime, tempXmlUrl, sIntervalId) {
				that.getOwnerComponent().getModel().read(tempXmlUrl, {
					async: true,
					success: function (oData, oResponse1) {
						if (oData.VariantXml !== "") {
							that.getOwnerComponent().getModel().setUseBatch(true);
							that.oEditTable.setBusy(false);
							jQuery.sap.clearIntervalCall(sIntervalId);
							sRecXml = oData.VariantXml;
							oSaveData.RecXml = sRecXml;
							oSaveData.TestcaseName = sTestcaseName;
							oSaveData.TestcaseVersion = sTestcaseVersion;
							oSaveData.mode = "update";
							sap.m.MessageToast.show("Recording Done");
							that.oApp.setBusy(false);
							/*that.getRouter().myNavToWithoutHash({
								currentView: that.getView(),
								targetViewName: "startv2appli.view.saveTestcase",
								targetViewType: "XML"
							});
							that.oEventBus.publish("startv2appli.controller.saveTestcase", "onNavigateAfterRecord", oSaveData);*/
							that.editTable(sRecXml);
						}
					},
					error: function (oError) {
						that.oApp.setBusy(false);
					}
				});
			}

			function getRecXML() {
				that.getOwnerComponent().getModel().create(sServiceurl, oAddStepPayload, {
					async: true,
					success: function (oData, oResponse) {
						sTcGuid = oData.TcId;
						/*if (!sTcGuid) {
							sTcGuid = oData.RecordingId;
						}*/
						var startTime = Date.now();
						var tempXmlUrl = "/TestcaseXML_TempSet(TcRecId='" + sTcGuid + "')";
						var sIntervalId = jQuery.sap.intervalCall(5000, this, function () {
							pollForRecordingXML(startTime, tempXmlUrl, sIntervalId);
						});
					},
					error: function (oError) {
						that.getOwnerComponent().getModel().setUseBatch(true);
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						sap.m.MessageToast.show(sResponseMessage);
						that.oApp.setBusy(false);
					}
				});
			}
			try {
				this.closeAutoLoginDialog();
				sTestcaseName = that.oTestcaseDetailsModel.getProperty("/testcaseName");
				sTestcaseVersion = that.oTestcaseDetailsModel.getProperty("/testcaseVersion");
				sAddEventId = oEvent.getSource().getId();
				aSelectedRows = this.oEditTable.getSelectedContexts();
				if (aSelectedRows.length !== 1) {
					MessageBox.alert("Please select only one row for Add steps", {
						title: "Invalid Selection"
					});
				} else {
					var sPath = aSelectedRows[0].getPath();
					iStepNo = sPath.substring(sPath.lastIndexOf("/") + 1);
					/*if (sAddEventId.includes("addStepBelow")) {
						++iStepNo;
					}*/
					if (_isBelow) {
						++iStepNo;
					}
					oActivityEditModel = this.oEditTable.getModel("activityListModelEdit");
					aStepsArray = oActivityEditModel.getProperty("/activity");
					// var sUrl = btoa("https://oc7-715.wdf.sap.corp");
					sOriginalXml = this.oTestcaseDetailsModel.getProperty("/variantXml");
					if (sOriginalXml) {
						try {
							oStepData = this.XMLUtils.parseTCXML(decodeURIComponent(atob(sOriginalXml)));
						} catch (e1) {
							oStepData = this.XMLUtils.parseTCXML(atob(sOriginalXml));
						}
					} else {
						oStepData = {
							testData: {},
							testStepsModel: []
						};
					}
					sUrl = oStepData.testData.completeUrl;
					aUrlParams = oStepData.testData.finalParameter;
					jQuery.each(aUrlParams, function (iIndex, oParameter) {
						var sParamName = oParameter.TestplanName === undefined ? "" : oParameter.TestplanName;
						var sParamValue = oParameter.urlvalue === undefined ? "" : oParameter.urlvalue;
						sUrlParams = sUrlParams.concat(sParamName).concat("=").concat(sParamValue);
						if (iIndex < aUrlParams.length - 1) {
							sUrlParams = sUrlParams.concat("&");
						}
					});
					var sUiTechnology = this.oTestcaseData.UiTechnology;
					var semanticobj2 = oStepData.testData.semanticObject;
					if (!semanticobj2) {
						semanticobj2 = "";
					}
					if (sUiTechnology === "07") {
						this.oTestcaseDetailsModel.setProperty("/isCRMWebUI", "X");
					} else {
						this.oTestcaseDetailsModel.setProperty("/isCRMWebUI", "");
					}
					//sXmlString = btoa(encodeURIComponent(this.XMLUtils.formXML(aStepsArray, sUrl, aUrlParams, sUiTechnology, semanticobj2)));
					var versionNumber = Number(this.oDetailPage.getModel("jarVersionModel").getProperty("/Installedversion"));
					if (versionNumber < 113) {
						sXmlString = btoa(this.XMLUtils.formXML(aStepsArray, sUrl, aUrlParams, sUiTechnology, semanticobj2));
					} else {
						sXmlString = btoa(encodeURIComponent(this.XMLUtils.formXML(aStepsArray, sUrl, aUrlParams, sUiTechnology, semanticobj2)));
					}
					oAddStepPayload = {
						"Ip": "",
						"Sdc": this.oTestcaseDetailsModel.getProperty("/systemData"),
						"Targetsystem": this.oTestcaseDetailsModel.getProperty("/targetSystem"),
						"Url": btoa(sUrl),
						"UrlParam": btoa(sUrlParams),
						"TcId": "",
						"StepNo": iStepNo.toString(),
						"TestcaseXml": sXmlString,
						"Autologin": this.oTestcaseDetailsModel.getProperty("/autoLogin"),
						"Browser": this.oTestcaseDetailsModel.getProperty("/browser"),
						"Crmwebui": this.oTestcaseDetailsModel.getProperty("/isCRMWebUI")
					};
					sServiceurl = "/RecTestcaseSet";
					this.oEditTable.setBusy(true);
					jQuery.sap.delayedCall(1000, this, function () {
						that.getOwnerComponent().getModel().setUseBatch(false);
						getRecXML();
					});
				}
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		onDeleteSteps: function (oEvent) {
			// var aCustomCodeEditSteps = this.aCustomCodeEditArray;
			var splitApp = this.getView().getParent().getParent();
			var detailViewController = splitApp.getDetailPages()[0].getController();
			this.Utils.removeSteps(this.oEditTable, this.mCustomCodeEditMap, detailViewController);
		},
		oFailedRule: function (oContext) {
			if (oContext.Status === "Failed") {

				return true;

			}
		},
		oPassedRule: function (oContext) {
			if (oContext.Status === "Passed") {

				return true;

			}

		},
		oOptionalRule: function (oContext) {
			if (oContext.Status === "Optional") {

				return true;

			}

		},
		renderAnalytics: function () {
			//                1.Get the id of the VizFrame

			this.renderPerf();
			this.renderExecutionsSummary();

			var oVizFrame = this.getView().byId("chartAnalytics");

			var oFeeds = [
				new sap.viz.ui5.controls.common.feeds.FeedItem({
					uid: "valueAxis",
					type: "Measure",
					values: ["Number of Steps"]
				}),
				new sap.viz.ui5.controls.common.feeds.FeedItem({
					uid: "categoryAxis",
					type: "Dimension",
					values: ["Executed On"]
				}),
				new sap.viz.ui5.controls.common.feeds.FeedItem({
					uid: "color",
					type: "Dimension",
					values: ["Status"]
				})
			];
			oVizFrame.setVizProperties({
				valueAxis: {
					label: {
						formatString: 'u'
					}
				},
				title: {
					text: ""
				},
				plotArea: {

					dataPointStyle: {

						rules: [{

							callback: this.oFailedRule,

							properties: {

								color: "#ff704d"

							},
							displayName: "Failed"

						}, {

							callback: this.oPassedRule,

							properties: {

								color: "#99ff66"

							},
							displayName: "Passed"

						}, {

							callback: this.oOptionalRule,

							properties: {

								color: "#ffff66"

							},
							displayName: "Optional"

						}]

					}

				}
			});

			oVizFrame.setVizType("stacked_bar");

			for (var i = 0, len = oFeeds.length; i < len; i++)
				oVizFrame.addFeed(oFeeds[i]);

			this.changeCarouselImage();
		},
		changeCarouselImage: function () {

		},
		renderExecutionsSummary: function () {
			var oVizFrame = this.getView().byId("allExecutionsAnalytics");

			var feedValueAxis = new sap.viz.ui5.controls.common.feeds.FeedItem({
					'uid': "size",
					'type': "Measure",
					'values': ["Number"]
				}),
				feedCategoryAxis = new sap.viz.ui5.controls.common.feeds.FeedItem({
					'uid': "color",
					'type': "Dimension",
					'values': ["Status"]
				});
			oVizFrame.addFeed(feedValueAxis);
			oVizFrame.addFeed(feedCategoryAxis);

			oVizFrame.setVizProperties({
				title: {
					text: ""
				},
				plotArea: {
					dataLabel: {

						visible: true

					},

					dataPointStyle: {

						rules: [{

							callback: this.oFailedRule,

							properties: {

								color: "#ff704d"

							},
							displayName: "Failed"

						}, {

							callback: this.oPassedRule,

							properties: {

								color: "#99ff66"

							},
							displayName: "Passed"

						}]

					}

				}

			});
			oVizFrame.setVizType('pie');
		},

		renderPerf: function () {
			var oVizFrame = this.getView().byId("performanceAnalytics");
			var feedValueAxis = new sap.viz.ui5.controls.common.feeds.FeedItem({
					'uid': "valueAxis",
					'type': "Measure",
					'values': ["Execution Time(in secs)"]
				}),
				feedCategoryAxis2 = new sap.viz.ui5.controls.common.feeds.FeedItem({
					'uid': "categoryAxis",
					'type': "Dimension",
					'values': ["Log Number"]
				});
			oVizFrame.addFeed(feedValueAxis);

			oVizFrame.addFeed(feedCategoryAxis2);
			oVizFrame.setVizProperties({
				plotArea: {
					colorPalette: "#99ff66",
					dataLabel: {

						visible: true

					}

				}
			});
			oVizFrame.setVizProperties({
				title: {
					text: ""
				}

			});
			oVizFrame.setVizType('line');
		},

		oFilter: function (object) {
			return (object.Status === "Passed");
		},

		getFailedAndPassedStepsData: function (logModel) {
			var array = logModel.getProperty("/results");

			var failed = 0;
			var passed = 0;

			for (var i = 0; i < array.length; i++) {
				if (array[i].Status === "Failed") {
					failed++;
				} else {
					passed++;
				}
			}
			var oData = {
				"results": [{
					Number: failed,
					Status: "Failed"

				}, {
					Number: passed,
					Status: "Passed"

				}]
			};

			var oAllModel = new sap.ui.model.json.JSONModel({});
			oAllModel.setData(oData);

			return oAllModel;
		},
		getAnalyticsData: function () {

			var analyticsSerUrl = "/AnalyticsSet";
			var oVizFrame = this.getView().byId("chartAnalytics");
			var oChartDataset = new sap.viz.ui5.data.FlattenedDataset({
				dimensions: [{
					name: "Executed On",
					value: "{ExecutedOn}"
				}, {
					name: "Status",
					value: "{Status}"
				}],
				measures: [{
					name: "Number of Steps",
					value: "{Steps}"
				}],
				data: {
					path: "/results"
				}
			});

			oVizFrame.setDataset(oChartDataset);

			var oFilters = [];
			var testCaseFilter = new sap.ui.model.Filter("TestcaseName", sap.ui.model.FilterOperator.EQ, this.sTestcaseName);
			oFilters.push(testCaseFilter);
			if (this.sTestcaseVersion !== undefined) {
				var testCaseVersionFilter = new sap.ui.model.Filter("Version", sap.ui.model.FilterOperator.EQ, this.sTestcaseVersion);
				oFilters.push(testCaseVersionFilter);
			}
			var oEmptyModel = new JSONModel({});
			if (timeFilter !== null) {
				oFilters.push(timeFilter);
			}
			if (userFilter !== null) {
				oFilters.push(userFilter);
			}
			oVizFrame.setBusy(true);
			this.getOwnerComponent().getModel().read(analyticsSerUrl, {
				async: true,
				filters: oFilters,
				success: function (oData, oResponse) {
					oVizFrame.setBusy(false);
					for (var i = 0; i < oData.results.length; i++) {
						oData.results[i].ExecutedOn = that.dateTime(oData.results[i].ExecutedOn);
					}
					var jsonModel = new sap.ui.model.json.JSONModel(oResponse.data);
					oVizFrame.setModel(jsonModel);
				},
				error: function (oError) {
					oVizFrame.setBusy(false);
					that.showErrorMessage("Could not retrieve analytics data");
					oVizFrame.setModel(oEmptyModel);
				}
			});

		},
		dateTime: function (value) {
			if (value) {
				if (typeof (value) === "string" && value.indexOf("IST") !== -1) {
					value = value.replace(/IST/g, "GMT+0530");
				} else if (typeof (value) === "string" && value.indexOf("CEST") !== -1) {
					value = value.replace(/CEST/g, "GMT+0530");
				}
				var oDateFormat = sap.ui.core.format.DateFormat.getDateTimeInstance({
					source: {
						pattern: "yyyy-MM-dd"
					},
					style: "medium"
				});
				return oDateFormat.format(new Date(value));
			} else {
				return value;
			}
		},
		evaluateLogData: function (data, parsedLogData) {
			var oEmptyModel = new JSONModel({});
			if (data.results.length !== 0) {
				// Clone data so that logs can be shown in descending order
				var oLogs = jQuery.extend(true, {}, data);
				var length = oLogs.results.length;
				for (var i = length, j = 0; i > 0 && j < length; i-- && j++) {
					oLogs.results[j].SerialNum = i;
				}
				var jsonModel = new sap.ui.model.json.JSONModel(oLogs);
				var detailsModel = this.getFailedAndPassedStepsData(jsonModel);

				var oPerfFrame = this.getView().byId("performanceAnalytics");
				var oPerfDataset = new sap.viz.ui5.data.FlattenedDataset({
					dimensions: [{
						name: 'Log Number',
						value: "{Lognr}"
					}],

					measures: [{
						name: 'Execution Time(in secs)',
						value: '{ExecutionTime}'
					}],

					data: {
						path: "/results",
						filters: [new sap.ui.model.Filter("Status", sap.ui.model.FilterOperator.EQ, 'Passed')]
					}
				});
				oPerfFrame.setDataset(oPerfDataset);

				var oExecutionSummaryFrame = this.getView().byId("allExecutionsAnalytics");
				var oExecutionDataset = new sap.viz.ui5.data.FlattenedDataset({
					dimensions: [{
						name: 'Status',
						value: "{Status}"
					}],

					measures: [{
						name: 'Number',
						value: '{Number}'
					}],

					data: {
						path: "/results"
					}
				});
				oExecutionSummaryFrame.setDataset(oExecutionDataset);

				this.oView.byId("logHistoryTable").setModel(jsonModel, "OldLogsModel");
				oPerfFrame.setModel(jsonModel);
				oExecutionSummaryFrame.setModel(detailsModel);
				var lastLogModel = new JSONModel();
				this.getView().byId("consoleLogTableDetails").setVisible(false);
				this.getView().byId("abapDumpsPanel").setVisible(false);
				var logObject = parsedLogData.logObject;

				if (logObject.consoleLogs) {
					var consoleLogPanel = this.getView().byId("consoleLogTableDetails");
					consoleLogPanel.setVisible(true);
					var oTitleWithCount = this.resourceBundle.getText("XTIT.CONSOLE_LOGS_COUNT", logObject.consoleLogs.length);
					consoleLogPanel.setHeaderText(oTitleWithCount);

				}
				if (logObject.abapDumps) {
					var abapDumpsPanel = this.getView().byId("abapDumpsPanel");
					abapDumpsPanel.setVisible(true);
					var oTitleWithCount = this.resourceBundle.getText("XTIT.ABAP_DUMPS_COUNT", logObject.abapDumps.length);
					abapDumpsPanel.setHeaderText(oTitleWithCount);
				}
				lastLogModel = new JSONModel(logObject);
				this.getView().byId("logTableDetails").setModel(lastLogModel, "logDetailsModel");
				this.getView().byId("consoleLogTable").setModel(lastLogModel, "logDetailsModel");
				this.getView().byId("abapDumpsTable").setModel(lastLogModel, "logDetailsModel");
				this.getView().byId("abapDumpsTableDetails").setModel(lastLogModel);
			} else {
				this.getView().byId("performanceAnalytics").setModel(oEmptyModel);
				this.getView().byId("logHistoryTable").setModel(oEmptyModel);
				this.getView().byId("consoleLogTable").setModel(oEmptyModel, "logDetailsModel");
				this.getView().byId("abapDumpsTableDetails").setModel(oEmptyModel, "logDetailsModel");
				// //	this.getView()this.getView()this.getView().byId("displayLastLogDetails").setModel(oEmptyModel);
				this.getView().byId("allExecutionsAnalytics").setModel(oEmptyModel);
				this.getView().byId("logTableDetails").setModel(oEmptyModel, "logDetailsModel");
				this.getView().byId("consoleLogTableDetails").setVisible(false);
				this.getView().byId("abapDumpsPanel").setVisible(false);
			}

		},

		onVersionChange: function () {
			if (!this.oTestcaseData) {
				MessageBox.error("Invalid test data!");
				return;
			}
			if (!this._oInfoDialogVersion) {
				this._oInfoDialogVersion = sap.ui.xmlfragment("startv2appli.fragment.versionchangedialog", this);
			}

			this.versionModel.setProperty("/TransportPkg", "$TMP");
			this.versionModel.setProperty("/TestCaseName", this.oTestcaseDetailsModel.getProperty("/testcaseName"));
			this.versionModel.setProperty("/TestCaseDescription", this.oTestcaseDetailsModel.getProperty("/testcaseDescription"));
			this.versionModel.setProperty("/Sdc", this.oTestcaseDetailsModel.getProperty("/systemData"));
			this.versionModel.setProperty("/Rfc", this.oTestcaseDetailsModel.getProperty("/targetSystem"));
			this.versionModel.setProperty("/SoftwareComp", "");
			this.versionModel.setProperty("/ReleaseId", "");
			this.versionModel.setProperty("/Version", "");

			this._oInfoDialogVersion.setModel(this.versionModel, "versionModel");
			this.getView().setModel(this.versionModel, "versionModel");
			this._oInfoDialogVersion.open();

			sap.ui.getCore().byId("record_btn").setEnabled(false);
			// sap.ui.getCore().byId("create_btn").setEnabled(false);
		},

		versionClick: function (oEvent) {
			var oButton = oEvent.getSource();
			if (!this._actionSheetProcess) {
				this._actionSheetProcess = sap.ui.xmlfragment("startv2appli.fragment.ActionsheetforVersion", this);
				this.getView().addDependent(this._actionSheetProcess);
			}
			this._actionSheetProcess.openBy(oButton);
		},

		onCreateVersion: function (oEvent) {
			if (!this._oCreateDialog1) {
				this._oCreateDialog1 = sap.ui.xmlfragment(
					"startv2appli.fragment.CreateTestcase",
					this
				);
			}
			if (!this._oCreateDialog1.isOpen()) {
				this._oCreateDialog1.open();
			}
			this.versionModel = new JSONModel({
				TransportPkg: "",
				TransportReq: "",
				TestCaseName: "",
				TestCaseDescription: "",
				Sdc: "",
				Rfc: "",
				Version: "",
				SoftwareComp: "",
				ReleaseId: ""
			});
			this.getView().setModel(this.versionModel, "versionModel");
			this.setCreationMode(oEvent.getSource().data("context"));
		},

		onVersionMngtAdditem: function (oEvent) {
			if (!this._oCreateDialogvermngt) {
				this._oCreateDialogvermngt = sap.ui.xmlfragment(
					"swdialogid", "startv2appli.fragment.SelectSdcRfcforVersion",
					this
				);
			}

			this.versiondatamngtModel = new JSONModel({
				TransportPkg: "",
				TransportReq: "",
				TestCaseName: "",
				TestCaseDescription: "",
				sdc: this.oTestcaseData.Sdc,
				rfc: this.oTestcaseData.TgtSystem,
				Version: "",
				SoftwareComp: "",
				ReleaseId: ""
			});
			this._oCreateDialogvermngt.setModel(this.versiondatamngtModel, "versiondatamngtModel");
			this.getView().setModel(this.versiondatamngtModel, "versiondatamngtModel");
			/*this.versiondatamngtModel.setProperty("/Sdc", this.oTestcaseDetailsModel.getProperty("/systemData"));
			this.versiondatamngtModel.setProperty("/Rfc", this.oTestcaseDetailsModel.getProperty("/targetSystem"));*/
			if (!this._oCreateDialogvermngt.isOpen()) {
				this._oCreateDialogvermngt.open();
			}

			//this.setCreationMode(oEvent.getSource().data("context"));
		},
		onSelectVerMngtsw: function (oEvent) {
			this.scformula = oEvent.getParameter("selectedItem").getProperty("title");
			this.relFormula = oEvent.getParameter("selectedItem").getAttributes()[0].getProperty("text");
			this.splevelFormula = oEvent.getParameter("selectedItem").getAttributes()[1].getProperty("text");
			this.versiondatamngtModel.setProperty("/SoftwareComp", this.scformula);
			this._oCreateDialogvermngt.setModel(this.versiondatamngtModel, "versiondatamngtModel");
			/*this._oCreateDialogvermngt.close();
			this._oCreateDialogvermngt.destroy();
			this._oCreateDialogvermngt = null;*/
			//this.addsoftwareCompValuedialog();

		},

		onStartRecType: function () {
			that.oModel = that.getOwnerComponent().getModel();
			var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
			var sSdc = oTestCaseCreationModel.getProperty("/sdc");
			var sRfc = oTestCaseCreationModel.getProperty("/rfc");
			that.oModel.read("/CompRelSet", {
				filters: [new sap.ui.model.Filter("Sdc", sap.ui.model.FilterOperator.EQ, sSdc),
					new sap.ui.model.Filter("Testsystem", sap.ui.model.FilterOperator.EQ, sRfc)
				],
				async: true,
				success: function (data) {
					var value = data.results;
					if (value.length <= 0) {
						sap.m.MessageBox.error("The selected SDC and RFC does not contain any software component");
						return;
					} else {
						that.onstartRec();
					}
				},
				error: function (oError) {
					var sResponseMessage = that.Utils.getErrorMessage(oError);
					sap.m.MessageBox.error(sResponseMessage);
					return;
				}
			});
		},

		onstartRec: function () {
			var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
			var testcaseType = oTestCaseCreationModel.getProperty("/testcaseType");
			switch (testcaseType.toUpperCase()) {
			case "MANUAL":
				this.onManualTestcase();
				break;
			case "NONSTART":
				this.onNonStartTestcase();
				break;
			case "RECORD":
			default:
				this.onStartRec();
				break;
			}
		},

		onCancelRec: function () {
			var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
			this._oCreateDialog1.setBusy(false);
			this.clearModel(oTestCaseCreationModel);
			this._oCreateDialog1.close();
			this._oCreateDialog1.destroy();
			this._oCreateDialog1 = null;
			this._oStepData = null;
			if (this.systemHelpDialog) {
				this.systemHelpDialog.destroy();
				this.systemHelpDialog = null;
			}
			this.getView().getModel("versionModel").setData({});
			this.setCreationMode("");
			//			this.clearModel(this.getView().getModel("versionModel"));
		},

		onStartRec: function () {
			var that = this;
			var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
			var versiondata = this.oTestcaseData;
			var tcGuid;
			var createData = {};
			var oSaveData = {};
			var sRecXml;
			var oOriginalTcName = versiondata.TestcaseName;
			var oOriginalTcVersion = versiondata.Version;
			var odescriptn = versiondata.Description;
			var parsedXml;
			var oUrlData;
			this._oCreateDialog1.setBusy(true);

			function pollForRecordingXML(startTime, tempXmlUrl, sIntervalId) {
				that.getOwnerComponent().getModel().read(tempXmlUrl, {
					async: true,
					success: function (oData, oResponse1) {
						if (oData.VariantXml !== "") {
							that.getOwnerComponent().getModel().setUseBatch(true);
							jQuery.sap.clearIntervalCall(sIntervalId);
							sRecXml = btoa(encodeURIComponent(oData.VariantXml));
							oSaveData.RecXml = sRecXml;
							oSaveData.TestcaseName = oOriginalTcName;
							oSaveData.TestcaseVersion = oOriginalTcVersion;
							oSaveData.mode = "new";
							oSaveData.sdc = createData.Sdc;
							oSaveData.targetSystem = createData.Targetsystem;
							//	oSaveData.transportpackage=transportpackage;
							//	oSaveData.softwarecomponent=e;
							//	oSaveData.release=f;
							//	oSaveData.transportpackage=transportpackage;
							// sap.ui.sample.globalVar.recXML = recXml;
							// sap.ui.sample.globalVar.recsave = true;
							that.onCancelRec();
							//	MessageToast.show("Recording Done");
							//	that.showErrorMessage("Recording Done");
							//	that._oInfoDialogVersion.setBusy(false);
							that.getRouter().navTo("saveTestcase", {
								type: "Create",
								flagId: "true",
								tcname: oOriginalTcName,
								tcdesc: odescriptn,
								tcversion: oOriginalTcVersion,
								sdcver: createData.Sdc,
								rfcver: createData.Targetsystem
							}, true);
							jQuery.sap.delayedCall(1000, this, function () {
								that.oEventBus.publish("startv2appli.controller.saveTestcase", "onNavigateAfterRecord", oSaveData);
							});
						}
					},
					error: function (oError) {
						that._oInfoDialogVersion.setBusy(false);
						that.showErrorMessage("Recording failed");
						/*setTimeout(function() {
							pollForRecordingXML();
						}, 5000);*/
					}
				});
			}

			function getRecXML() {
				that.getOwnerComponent().getModel().create("/RecTestcaseSet", oUrlData, {
					async: true,
					success: function (oResponse) {
						tcGuid = oResponse.TcId;
						/*if (!tcGuid) {
							tcGuid = oResponse.RecordingId;
						}*/
						var startTime = Date.now();
						var tempXmlUrl = "/TestcaseXML_TempSet(TcRecId='" + tcGuid + "')?$format=json";
						var sIntervalId = jQuery.sap.intervalCall(5000, this, function () {
							pollForRecordingXML(startTime, tempXmlUrl, sIntervalId);
						});
					},
					error: function (oError) {
						that.getOwnerComponent().getModel().setUseBatch(true);
						that._oInfoDialogVersion.setBusy(false);
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						sap.m.MessageToast.show(sResponseMessage);
						//that.oncancelRec();
					}
				});
			}
			this.oModel = this.getOwnerComponent().getModel();
			this.oModel.setUseBatch(false);
			this.oModel.read("/ServerStatusCheckSet(Status='X')", {
				success: function (oData, oResponse) {
					if (oData.Status.toLowerCase() === "f") {
						that._oCreateDialog1.setBusy(false);
						MessageBox.error(
							new sap.m.FormattedText({
								htmlText: "START 2.0 service is not up and running. Please follow the installation process mentioned in the <a href='https://wiki.wdf.sap.corp/wiki/display/STARTtool/START+Installation'>START 2.0 Wiki</a>."
							})
						);
						that.getOwnerComponent().getModel().setUseBatch(true);
						return;
					} else if (oData.Status.toLowerCase() === "t") {
						createData.Ip = "";
						createData.Sdc = oTestCaseCreationModel.getProperty("/sdc");
						createData.Targetsystem = oTestCaseCreationModel.getProperty("/rfc");
						createData.Url = btoa(oTestCaseCreationModel.getProperty("/url"));
						createData.UrlParam = "";
						createData.autoLogin = oTestCaseCreationModel.getProperty("/autoLogin");
						var aUrlParams = oTestCaseCreationModel.getProperty("/urlParam");
						createData.UrlParam = "";
						that.setCreationMode("");
						jQuery.each(aUrlParams, function (iIndex, oParameter) {
							var sParamName = oParameter.TestplanName === undefined ? "" : oParameter.TestplanName;
							var sParamValue = oParameter.urlvalue === undefined ? "" : oParameter.urlvalue;
							if (sParamName === "TESTINGMODE" && sParamValue === "") {
								// Do not add empty TESTINGMODE params
							} else {
								createData.UrlParam = createData.UrlParam.concat(sParamName).concat("=").concat(sParamValue);
							}
							if (iIndex < aUrlParams.length - 1) {
								createData.UrlParam = createData.UrlParam.concat("&");
							}
						});
						createData.UrlParam = btoa(createData.UrlParam);
						oUrlData = {
							"Ip": createData.Ip,
							"Sdc": createData.Sdc,
							"Targetsystem": createData.Targetsystem,
							"Url": createData.Url,
							"UrlParam": createData.UrlParam,
							"Autologin": createData.autoLogin
						};
						jQuery.sap.delayedCall(1000, this, function () {
							that.getModel().setUseBatch(false);
							getRecXML();
						});
					}
				}
			});
		},

		saveChanges_version: function () {
			var that = this;
			//var sXmlString = btoa(this.XMLUtils.formXML(oStepsArray, "")); //base64 encode for xml
			var sXmlString = this.oTestcaseDetailsModel.getProperty("/variantXml");
			var sUserTarget = this.oTestcaseDetailsModel.getProperty("/userTarget");
			var oVersionModel;
			if (this._oInfoDialogVersion) {
				this._oInfoDialogVersion.setBusy(true);
				oVersionModel = this._oInfoDialogVersion.getModel("versionModel");
			}
			/*if (this.XMLUtils.hasCustomCode(sXmlString)) {
				MessageBox.error("Copy of test case with custom code is not supported in START V2 yet");
				this.closeInfoDialogVersion();
				return;
			}*/
			var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
			var testcaseName = oVersionModel.getProperty("/TestCaseName");
			var sDescription = oVersionModel.getProperty("/TestCaseDescription");
			var testcaseVersion = oVersionModel.getProperty("/Version");
			var sSdc = oVersionModel.getProperty("/Sdc");
			var sTargetSystem = oVersionModel.getProperty("/Rfc");
			var sUiTech = this.oTestcaseDetailsModel.getProperty("/uiTech");
			var sSPlevel = oVersionModel.getProperty("/SpLevel");
			var softcomp = oVersionModel.getProperty("/SoftwareComp");
			var sysrel = oVersionModel.getProperty("/ReleaseId");
			var testcasePackage = oVersionModel.getProperty("/TransportPkg");
			// var testcasePackage = sap.ui.getCore().byId("testcasePackage").getValue();
			var uname, httpDest, client, language;

			if (!(testcaseName && sDescription && sSdc && sTargetSystem && softcomp && sysrel && testcaseVersion)) {
				MessageBox.error("Enter the mandatory fields");
				that._oInfoDialogVersion.setBusy(false);
				return;
			}
			// Validation for package when test case name starts with Z/Y
			if ((testcaseName.toUpperCase().startsWith("Z") || testcaseName.toUpperCase().startsWith("Y")) && testcasePackage !== "$TMP") {
				MessageBox.error(that.resourceBundle.getText("MSG_INVALID_PACKAGE"));
				that._oInfoDialogVersion.setBusy(false);
				return;
			}
			var oVersionValidationRegex = /^[\d]+$/gi;
			var bIsVersionValid = oVersionValidationRegex.test(testcaseVersion);
			if (!bIsVersionValid || testcaseVersion < 1) {
				sap.m.MessageBox.error("Enter a valid Version");
				that._oInfoDialogVersion.setBusy(false);
				return;
			}

			var sdcFilter = new sap.ui.model.Filter("Sdc", sap.ui.model.FilterOperator.EQ, sSdc);
			var targetSystemFilter = new sap.ui.model.Filter("Testsystem", sap.ui.model.FilterOperator.EQ, sTargetSystem);
			this.getOwnerComponent().getModel().read("/TargetSystemSet", {
				filters: [sdcFilter, targetSystemFilter],
				async: true,
				success: function (oData, oResponse) {
					var oModel = new sap.ui.model.json.JSONModel();
					oModel.setData(oData);
					var result = oModel.getProperty("/results");
					if (!result || result.length === 0) {
						uname = "";
						httpDest = "";
						client = "";
						language = "";
					} else {
						uname = result[0].HttpUser;
						httpDest = result[0].HttpDest;
						client = result[0].Client;
						language = result[0].Language;
					}
					var urlVal = "";
					var urlPara = "";
					var stepData;
					if (sXmlString) {
						try {
							stepData = that.XMLUtils.parseTCXML(decodeURIComponent(atob(sXmlString)));
						} catch (e) {
							stepData = that.XMLUtils.parseTCXML(atob(sXmlString));
						}
					} else {
						MessageBox.error("Invalid test case!");
						return;
					}
					var xmlURL = stepData.testData.completeUrl;
					if (xmlURL && xmlURL !== "") {
						urlVal = xmlURL;
						urlPara = xmlURL.split("#")[1];
					}
					if (httpDest) {
						urlVal = "https://" + httpDest;
						if (client) {
							urlVal = urlVal + "?" + "sap-client=" + client;
							if (language) {
								urlVal = urlVal + "&" + "sap-language=" + language;
							}
						} else if (language) {
							urlVal = urlVal + "?" + "sap-language=" + language;
						}
						if (urlPara) {
							urlVal = urlVal + "#" + urlPara;
						}
						var baseUrl = urlVal;
						//Adding URL Parameters
						var aUrlParams = stepData.testData.finalParameter;
						var sUrlParams = "";
						if (aUrlParams.length > 0) {
							jQuery.each(aUrlParams, function (iIndex, oParameter) {
								var sParamName = oParameter.TestplanName === undefined ? "" : oParameter.TestplanName;
								var sParamValue = oParameter.urlvalue === undefined ? "" : oParameter.urlvalue;
								if (sParamName === "TESTINGMODE" && sParamValue === "") {
									// Do not add empty TESTINGMODE params
								} else {
									sUrlParams = sUrlParams.concat(sParamName).concat("=").concat(sParamValue);
									if (iIndex < aUrlParams.length - 1) {
										sUrlParams = sUrlParams.concat("&");
									}
								}
							});
						}
						if (sUrlParams.length > 0) {
							urlVal = urlVal + "?" + sUrlParams;
						}
						sXmlString = btoa(encodeURIComponent(that.XMLUtils.formXML(stepData.testStepsModel, baseUrl, aUrlParams, sUiTech, "")));
						var testcaseData = {
							"TestcaseName": testcaseName,
							"Version": testcaseVersion,
							"VariantXml": sXmlString,
							"UiTechnology": sUiTech,
							"SpLevel": sSPlevel,
							"Description": sDescription,
							"Sdc": sSdc,
							"TgtSystem": sTargetSystem,
							"SoftwareCompone": softcomp,
							"SysRelease": sysrel,
							"TransportPkg": testcasePackage,
							"TransportReq": "",
							"UserTarget": sUserTarget
						};
						if (testcaseName === "" || sDescription === "" || sSdc === "" || sTargetSystem === "" || softcomp === "" || sysrel ===
							"" ||
							testcaseVersion === "") {
							MessageBox.error("Enter the mandatory fields");
							that._oInfoDialogVersion.setBusy(false);
							return;
						} else {
							var oVersionValidationRegex = /^[\d]+$/gi;
							var bIsVersionValid = oVersionValidationRegex.test(testcaseVersion);
							if (!bIsVersionValid || testcaseVersion < 1) {
								sap.m.MessageBox.error("Enter a valid Version");
								// sap.ui.getCore().byId("Testcaseversion").setValue("");
								that._oInfoDialogVersion.setBusy(false);
								return;
							} else {
								that.oCopyPayloadVersion = testcaseData;
								if (testcasePackage !== "$TMP") {
									// Requires a transport request
									sMode = "copy_version";
									that._getTransportReq();
									return;
								}
								that._oInfoDialogVersion.setBusy(true);
								jQuery.sap.delayedCall(5000, that, function () {
									that._doCopyVersion(testcaseData);
								});
							}
						}
					}
				}
			});
		},

		_doCopyVersion: function (oCopyPayloadVersion) {
			var sVariantXml = this.oTestcaseDetailsModel.getProperty("/variantXml");
			var sTestcaseIdOld, sTestcaseUidOld;
			var oCustomCodeCopy = {};

			if (this.XMLUtils.hasCustomCode(sVariantXml)) {
				if (this.mCustomCodeMap.size === 0) {
					MessageBox.error("Test case corrupted. Cannot perform copy operation");
					this.onCopyCancel();
					return;
				}
				sTestcaseIdOld = this.mCustomCodeMap.entries().next().value[1].TestcaseId;
				sTestcaseUidOld = this.mCustomCodeMap.entries().next().value[1].TestcaseUid;
				oCustomCodeCopy.TestcaseIdOld = sTestcaseIdOld;
				oCustomCodeCopy.TestcaseUidOld = sTestcaseUidOld;
				var sUrl = "/Test_CaseSet";
				this.ODataHelper.callOData(this.getOwnerComponent().getModel(), sUrl, "POST", {}, oCopyPayloadVersion)
					.then(function (oData) {
						oCustomCodeCopy.TestcaseId = oData.VariantId;
						oCustomCodeCopy.TestcaseUid = oData.TestcaseId;
						oCustomCodeCopy.UiTechnology = oData.UiTechnology;
						oCustomCodeCopy.CopyTcFlag = true;
						oCustomCodeCopy.Version = oData.Version;
						oCustomCodeCopy.TestcaseName = oData.TestcaseName;
						/*var sTransportPkg = oData.TransportPkg;
						var sTransportReq = oData.TransportReq;
						var iCuscodes = that.aCustomCodeArray.length;*/

						that.getOwnerComponent().getModel().create("/CustomStepsSet", oCustomCodeCopy, {
							success: function (Data, oResponse) {
								that.closeInfoDialogVersion();
								var bReplace = sap.ui.Device.system.phone;
								that.getRouter().navTo("detail", {
									tcname: oCustomCodeCopy.TestcaseName,
									version: oCustomCodeCopy.Version
								}, bReplace);
								that.oEventBus.publish("startv2appli.controller.Master", "onNavAfterSave", "true");
								sap.m.MessageToast.show("Test case copied successfully");
							}
						});
					}).catch(function (oError) {
						//that.onCopyCancel();
						that.closeInfoDialogVersion();
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						MessageBox.error(sResponseMessage);
						that._oInfoDialogVersion.setBusy(false);
					});
			} else {
				that.getOwnerComponent().getModel().create("/Test_CaseSet", oCopyPayloadVersion, {
					async: true,
					success: function () {
						that._oInfoDialogVersion.setBusy(false);
						that.closeInfoDialogVersion();
						that.oEventBus.publish("startv2appli.controller.Master", "onNavAfterSave", "true");
						sap.m.MessageToast.show("Updated successfully");
					},
					error: function (oError) {
						that._oInfoDialogVersion.setBusy(false);
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						if (sResponseMessage === "Testcase already exists") {
							sap.m.MessageToast.show("Test case with same name and version already exists");
						} else {
							sap.m.MessageToast.show(sResponseMessage);
						}
						// that.closeInfoDialogVersion();
					}
				});
			}
		},

		closeInfoDialogVersion: function () {
			this._oInfoDialogVersion.setBusy(false);
			this._oInfoDialogVersion.close();
			this._oInfoDialogVersion.destroy();
			this._oInfoDialogVersion = null;
		},

		closeDialogVersionsoftcomp: function () {
			// this._oValueHelpversion.close();
			this._oValueHelpversion.destroy();
			this._oValueHelpversion = null;
			this.getView().byId("detailPage").setBusy(false);
		},

		closeDialogVersionsoftcomp1: function () {
			this._oValueHelpversion1.close();
			this.getView().byId("detailPage").setBusy(false);
		},

		closeDialogsoftcomp: function () {
			this._oValueHelpversion.close();
			this.getView().byId("detailPage").setBusy(false);
		},

		handleversionsdcItemClick: function (oEvent) {
			var selectedSdc = oEvent.getParameter("selectedItem").getProperty("title");
			var oModel = oEvent.getSource().getModel("versionModel");
			this.sdc = selectedSdc;
			if (oModel) {
				oModel.setProperty("/Sdc", selectedSdc);
				oModel.setProperty("/Rfc", "");
				oModel.setProperty("/SoftwareComp", "");
				oModel.setProperty("/ReleaseId", "");
				oModel.setProperty("/Version", "");
			} else {
				sap.ui.getCore().byId("sdcnameversion").setValue(selectedSdc); // {versionModel>/Sdc}
				sap.ui.getCore().byId("rfcnameversion").setValue(""); // {versionModel>/Rfc}
				sap.ui.getCore().byId("Softwarecomp").setValue(""); // {versionModel>/SoftwareComp}
				sap.ui.getCore().byId("releseid").setValue(""); // {versionModel>/ReleaseId}
				//	sap.ui.getCore().byId("splevelid").setValue("");
				sap.ui.getCore().byId("Testcaseversion").setValue(""); // {versionModel>/Version}
			}
			this.closeInfoDialog4();
		},

		/*additionaldetailsfunc: function() {
			var that = this;
			var a = this.sTestcaseName;
			var b = this.sTestcaseVersion;

			this.oModel = this.getOwnerComponent().getModel();
			this.oModel.read("/Test_CaseSet(TestcaseName='" + a + "',Version='" + b + "')", {

				success: function(data, oResponse) {

					var oJSONModel = new sap.ui.model.json.JSONModel();
					oJSONModel.setData({
						AdditionalDetails: data
					});
					that.getView().setModel(oJSONModel, "AdditionalDetailsModel");

				},
				error: function(data, oResponse) {
					//	MessageToast.show("Internal error");
				}
			});

		},*/
		handlesoftwareCompItemClick: function (oEvent) {
			var formula;
			var oSource;
			var oData;
			var release;
			if (sap.ui.getCore().byId("record_btn")) {
				sap.ui.getCore().byId("record_btn").setEnabled(true);
			}
			if (sap.ui.getCore().byId("create_btn")) {
				sap.ui.getCore().byId("create_btn").setEnabled(true);
			}
			formula = oEvent.getParameter("selectedItem").getProperty("title");
			oSource = oEvent.getSource();
			// oData = this._oValueHelpversion.getModel("versionModel").getData();
			release = oEvent.getParameter("selectedItem").getAttributes()[0].getProperty("text");
			var sSPlevel = oEvent.getParameter("selectedItem").getAttributes()[1].getProperty("text");
			if (this.isVersionOrCopy !== undefined && this.isVersionOrCopy.toLowerCase() === "copytc") {
				var oTestcaseCopyModel = this.oCopyDialog.getModel("testcaseDetails");
				oTestcaseCopyModel.setProperty("/softwareComponentCopy", formula);
				oTestcaseCopyModel.setProperty("/releaseCopy", release);
				oTestcaseCopyModel.setProperty("/SpLevelCopy", sSPlevel);
				if (isNaN(release) === false) {
					oTestcaseCopyModel.setProperty("/testcaseVersionCopy", release);
				} else {
					oTestcaseCopyModel.setProperty("/testcaseVersionCopy", "");
				}
			} else if (this.isVersionOrCopy !== undefined && this.isVersionOrCopy.toLowerCase() === "version") {
				var oVersionCopyModel = this._oInfoDialogVersion.getModel("versionModel");
				oVersionCopyModel.setProperty("/SoftwareComp", formula);
				oVersionCopyModel.setProperty("/ReleaseId", release);
				oVersionCopyModel.setProperty("/SpLevel", sSPlevel);
				if (isNaN(release) === false) {
					oVersionCopyModel.setProperty("/Version", release);
				} else {
					oVersionCopyModel.setProperty("/Version", "");
				}
			}
			this.closeDialogVersionsoftcomp();

		},
		handleversionrfcItemClick: function (oEvent) {
			var formula = oEvent.getParameter("selectedItem").getProperty("title");
			sap.ui.getCore().byId("rfcnameversion").setValue(formula);
			sap.ui.getCore().byId("Softwarecomp").setValue("");
			sap.ui.getCore().byId("releseid").setValue("");
			//	sap.ui.getCore().byId("splevelid").setValue("");
			sap.ui.getCore().byId("Testcaseversion").setValue("");
			this.closeInfoDialog5();

		},

		handlesoftwareCompClick: function (oEvent) {
			if (sap.ui.getCore().byId("record_btn")) {
				sap.ui.getCore().byId("record_btn").setEnabled(true);
			}
			if (sap.ui.getCore().byId("create_btn")) {
				sap.ui.getCore().byId("create_btn").setEnabled(true);
			}
			//     sap.ui.getCore().byId("versnbtn").setEnabled(true);
			var oSource = oEvent.getSource();
			var formula = oSource.getProperty("title");
			var oData = this._oValueHelpversion1.getModel("versionModel").getData();

			var versionData = {
				"Release": "",
				"Extrelease": ""
			};
			versionData.Release = oEvent.getSource().oBindingContexts.versionModel.getModel().getProperty(oSource.getBindingContextPath())
				.Release;
			versionData.Extrelease = oEvent.getSource().oBindingContexts.versionModel.getModel().getProperty(oSource.getBindingContextPath())
				.Extrelease;
			sap.ui.getCore().byId("idrel").setValue(versionData.Release);
			//	sap.ui.getCore().byId("splevelid").setValue(versionData.Extrelease);
			/*	if (isNaN(versionData.Release) === false) {
					sap.ui.getCore().byId("Testcaseversion").setValue(versionData.Release);
				} else {
					sap.ui.getCore().byId("Testcaseversion").setValue("");

				}*/
			sap.ui.getCore().byId("idsoftcomp").setValue(formula);

			var oVersionDataMdl = this.getView().getModel('VersionData');

			/*	if (oVersionDataMdl === undefined) {
					oVersionDataMdl = new sap.ui.json.JSONModel();
					this.getView().setModel(oVersionDataMdl, "VersionData");
				}*/

			this.closeDialogVersionsoftcomp1();

		},
		handleSDCValueHelp: function () {
			if (!this._oValueHelp) {
				this._oValueHelp = sap.ui.xmlfragment("sdcid", "startv2appli.fragment.VersionSDC", this);
			}
			jQuery.sap.syncStyleClass("sapUiSizeCompact", this.getView(), this._oValueHelp);
			this.getView().addDependent(this._oValueHelp);
			this._oValueHelp.open();
			that.oModel = that.getOwnerComponent().getModel();
			that.oModel.read("/SDCSet", {
				success: function (data) {
					var value = [];
					value = data.results;
					var oJSONModel = new sap.ui.model.json.JSONModel();
					oJSONModel.setData({
						scenario: value
					});
					that.getView().setModel(oJSONModel, "scenarioModel");
					var oModelList = new sap.ui.model.json.JSONModel();
					var a = that.getView().getModel("scenarioModel").getData();
					oModelList.setData(a);
					oModelList.setSizeLimit(9999);
					that._oValueHelp.setModel(oModelList, "scenarioModel");
				}
			});
		},

		handleRFCValueHelp: function (oEvent) {
			var oSource = oEvent.getSource();
			if (!this._oValueHelpRFC) {
				this._oValueHelpRFC = sap.ui.xmlfragment("aa", "startv2appli.fragment.VersionRFC", this);
			}
			jQuery.sap.syncStyleClass("sapUiSizeCompact", this.getView(), this._oValueHelpRFC);
			this.getView().addDependent(this._oValueHelpRFC);
			this._oValueHelpRFC.open();
			this._oValueHelpRFC.setBusy(true);
			that.oModel = that.getOwnerComponent().getModel();
			var oModel = oSource.getModel("versionModel");
			var sdcval;
			if (oModel) {
				sdcval = oModel.getProperty("/Sdc");
			} else {
				sdcval = sap.ui.getCore().byId("sdcnameversion").getValue();
			}
			that.oModel.read("/TargetSystemSet", {
				filters: [new sap.ui.model.Filter("Sdc", sap.ui.model.FilterOperator.EQ, sdcval),
					new sap.ui.model.Filter("RfcType", sap.ui.model.FilterOperator.EQ, "3")
				],
				success: function (data) {
					var value = [];
					value = data.results;
					var oJSONModel = new JSONModel();
					oJSONModel.setData({
						scenario2: value
					});
					that.getView().setModel(oJSONModel, "scenario2Model");
					that._oValueHelpRFC.setBusy(false);
				},
				error: function (oError) {
					var oJSONModel = new JSONModel({
						scenario2: []
					});
					that.getView().setModel(oJSONModel, "scenario2Model");
					that._oValueHelpRFC.setBusy(false);
				}
			});
		},

		handlesoftwareCompValueHelp: function (oEvent) {
			this.isVersionOrCopy = oEvent.getSource().data("context");
			var oSource = oEvent.getSource();
			if (!this._oValueHelpversion) {
				this._oValueHelpversion = sap.ui.xmlfragment("sdcid_version", "startv2appli.fragment.f4helpsoftwarecomp", this);
			}
			jQuery.sap.syncStyleClass("sapUiSizeCompact", this.getView(), this._oValueHelpversion);
			this.getView().addDependent(this._oValueHelpversion);
			var dialogModel = that._oValueHelpversion.getModel("versionData");
			if (dialogModel !== undefined) {
				dialogModel.setData("");
			}
			that._oValueHelpversion.open();
			that._oValueHelpversion.setBusy(true);
			that.oModel = that.getOwnerComponent().getModel();
			var oModel;
			var oTestDetails = this.getView().getModel("testcaseDetailsModel");
			var sSdc = "";
			var sTargetSystem = "";

			if (this.isVersionOrCopy === "copyTC") {
				oModel = oSource.getModel("testcaseDetails");
				sSdc = oTestDetails.getProperty("/systemData");
				sTargetSystem = oTestDetails.getProperty("/targetSystem");
			} else if (this.isVersionOrCopy === "version") {
				oModel = oSource.getModel("versionModel");
				sSdc = oModel.getProperty("/Sdc");
				sTargetSystem = oModel.getProperty("/Rfc");
			}
			that.oModel.read("/CompRelSet", {
				filters: [new sap.ui.model.Filter("Sdc", sap.ui.model.FilterOperator.EQ, sSdc),
					new sap.ui.model.Filter("Testsystem", sap.ui.model.FilterOperator.EQ, sTargetSystem)
				],
				async: true,
				success: function (data) {
					var value = [];
					value = data.results;
					var oJSONModel = new sap.ui.model.json.JSONModel();
					oJSONModel.setData({
						version: value
					});
					that.getView().setModel(oJSONModel, "versionData");
					var oModelList = new sap.ui.model.json.JSONModel();
					var a = that.getView().getModel("versionData").getData();
					oModelList.setData(a);
					oModelList.setSizeLimit(9999);
					that._oValueHelpversion.setModel(oModelList, "versionData");
					that._oValueHelpversion.setBusy(false);
				},
				error: function (oError) {
					var sResponseMessage = that.Utils.getErrorMessage(oError);
					sap.m.MessageToast.show(sResponseMessage);
					that._oValueHelpversion.setBusy(false);
				}
			});
		},

		handledetailsSCompHelp: function () {
			var that = this;
			//	var NodataText ="Selected Target System does" + "\n" + "not have any with Type 3 and Type H/Type G RFC";
			if (!this._oValueHelpversion1) {
				this._oValueHelpversion1 = sap.ui.xmlfragment("sdcid_version1", "startv2appli.fragment.SoftwareCompfrag", this);
			}
			jQuery.sap.syncStyleClass("sapUiSizeCompact", this.getView(), this._oValueHelpversion1);
			this.getView().addDependent(this._oValueHelpversion1);
			var dialogModel = that._oValueHelpversion1.getModel("versionModel");
			if (dialogModel !== undefined) {
				dialogModel.setData("");
			}
			that._oValueHelpversion1.open();
			that._oValueHelpversion1.setBusy(true);
			that.oModel = that.getOwnerComponent().getModel();
			var oTestDetails = sap.ui.getCore().getModel("testcaseDetailsModel");
			//	var sSdc = oTestDetails.getProperty("/systemData");
			var sSdc = sap.ui.getCore().byId("additionalDetSdc").getValue();
			var sTargetSystem = sap.ui.getCore().byId("additionalDetRfc").getValue();
			//	var sTargetSystem = oTestDetails.getProperty("/targetSystem");
			//	var sTargetSystem = "OC7_715_S4H_TG_Q7W";

			// that.oModel.read("/CompRelSet?$filter= Sdc eq'" + sSdc + "' and Testsystem eq '" + sTargetSystem + "'&$format=json", {
			that.oModel.read("/CompRelSet", {
				filters: [new sap.ui.model.Filter("Sdc", sap.ui.model.FilterOperator.EQ, sSdc),
					new sap.ui.model.Filter("Testsystem", sap.ui.model.FilterOperator.EQ, sTargetSystem)
				],

				async: true,
				success: function (data) {
					//	sap.m.MessageToast.show("data coming successfully");

					var value = [];
					value = data.results;
					var oJSONModel = new sap.ui.model.json.JSONModel();
					oJSONModel.setData({
						version: value
					});
					that.getView().setModel(oJSONModel, "versionModel");

					var oModelList = new sap.ui.model.json.JSONModel();
					var a = that.getView().getModel("versionModel").getData();
					oModelList.setData(a);
					oModelList.setSizeLimit(9999);
					that._oValueHelpversion1.setModel(oModelList, "versionModel");
					/*	if(a.version.length===0){
								that._oValueHelpversion.getModel("versionModel").setProperty("/nodata", NodataText);
						}*/
					that._oValueHelpversion1.setBusy(false);

				},

				error: function (oError) {
					/*	var oModelList = new sap.ui.model.json.JSONModel();
						oModelList.setData("");
						sap.m.MessageToast.show(JSON.parse(oError.response.body).error.innererror.errordetails[0].message);

						//	sap.m.MessageToast.show("Cannot create as Username/Password not maintained properly");
						that._oValueHelpversion.setBusy(false);*/

					var sResponseMessage = that.Utils.getErrorMessage(oError);
					sap.m.MessageToast.show(sResponseMessage);
					that._oValueHelpversion1.setBusy(false);

				}

			});

		},

		handleProcessSearchRFC: function (evt) {
			var sValue = evt.getParameter("value");
			var oFilter = new sap.ui.model.Filter("Testsystem", sap.ui.model.FilterOperator.Contains, sValue);
			// sap.ui.core.Fragment.byId("aa", "RFCList").getBinding("items").filter([oFilter]);
			var oItemsBinding = evt.getSource().getBinding("items");
			oItemsBinding.filter(oFilter);
		},

		handleProcessSearchSDC: function (evt) {
			var sValue = evt.getParameter("value");
			var oFilter = new sap.ui.model.Filter("Sdc", sap.ui.model.FilterOperator.Contains, sValue);
			// sap.ui.core.Fragment.byId("sdcid", "sdcList").getBinding("items").filter([oFilter]);
			var oItemsBinding = evt.getSource().getBinding("items");
			oItemsBinding.filter(oFilter);
		},

		handleSearchsoftwareComp: function (evt) {

			var sValue = evt.getParameter("value");
			var oFilter = new sap.ui.model.Filter("Component", sap.ui.model.FilterOperator.Contains, sValue);
			// sap.ui.core.Fragment.byId("sdcid_version", "versionList").getBinding("items").filter([oFilter]);
			var oItemsBinding = evt.getSource().getBinding("items");
			oItemsBinding.filter(oFilter);
		},
		handleSearchsoftwareCompDetails: function (evt) {

			var sValue = evt.getParameters().newValue;
			var oFilter = new sap.ui.model.Filter("Component", sap.ui.model.FilterOperator.Contains, sValue);
			sap.ui.core.Fragment.byId("sdcid_version1", "versionList").getBinding("items").filter([oFilter]);

		},
		closeInfoDialog5: function () {

			// this._oValueHelpRFC.close();
			this.getView().byId("detailPage").setBusy(false);
		},
		closeInfoDialog4: function () {

			// this._oValueHelp.close();
			this.getView().byId("detailPage").setBusy(false);
		},

		setAnalyticSelection: function (evt) {
			var selectElement = this.getView().byId("selectlastN");

			if (selectElement !== null) {
				selectedTimePeriodForAnalytics = selectElement.getSelectedKey();
			} else {
				selectedTimePeriodForAnalytics = "last10";
				timeFilter = null;
			}
			if (selectedTimePeriodForAnalytics === "lastWeek") {
				timeFilter = new sap.ui.model.Filter("LastWeek", sap.ui.model.FilterOperator.EQ, true);
			} else if (selectedTimePeriodForAnalytics === "lastMonth") {
				timeFilter = new sap.ui.model.Filter("LastMonth", sap.ui.model.FilterOperator.EQ, true);
			} else {
				timeFilter = null;
			}
			this.getAnalyticsAndLogURL();
		},

		setUserSelection: function (evt) {
			var selectElement = this.getView().byId("selectUsers");
			if (selectElement === null) {
				selectedUserForAnalytics = "allUsers";
				userFilter = null;
			} else {
				selectedUserForAnalytics = selectElement.getSelectedKey();
			}
			if (selectedUserForAnalytics === "byMe") {
				userFilter = new sap.ui.model.Filter("Username", sap.ui.model.FilterOperator.EQ, "xyz");
			} else {
				userFilter = null;
			}
			this.getAnalyticsAndLogURL();
		},

		oncancelRec1: function () {
			this._oInfoDialogVersion.setBusy(false);
			var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
			this.clearModel(oTestCaseCreationModel);
			this._oInfoDialogVersion.close();
			this._oInfoDialogVersion.destroy();
			this._oInfoDialogVersion = null;
		},

		getAnalyticsAndLogURL: function () {
			this.displayLogDetails();
			var selectedIconTab = this.oIconTabBar.getSelectedKey();
			if (selectedIconTab === "Analytics") {
				this.getAnalyticsData();
			}

		},

		getLogXML: function (oEvent) {
			var model = this.getView().byId("logHistoryTable").getModel("OldLogsModel");
			var additionalDetailsModel;
			var path = oEvent.getSource().getBindingContext("OldLogsModel").getPath();
			var obj = model.getProperty(path);
			var sLogNumber = obj.Lognr;
			var oParsedLogData;
			var xmlJsonObj;
			var logModel;
			var logObject;
			var sAuditLogURL = "/AuditLogSet(Lognr='" + sLogNumber + "')";
			var sLogMetadataURL = "/LogMetadataSet(Lognr='" + sLogNumber + "')";
			that.ODataHelper.callOData(that.getOwnerComponent().getModel(), sAuditLogURL, "GET")
				.then(function (oLogData) {
					obj.AuditLogXml = oLogData.AuditLogXml;
					additionalDetailsModel = new sap.ui.model.json.JSONModel(obj);
					additionalDetailsModel.setProperty("/VariantName", oLogData.VariantName);
					oParsedLogData = that._parseLastLogXML(obj.AuditLogXml);
					logObject = oParsedLogData.logObject;
					xmlJsonObj = oParsedLogData.xmlJsonObj;
					logModel = new JSONModel(logObject);
					var sExecFailureReason;
					try {
						sExecFailureReason = xmlJsonObj.START_LOG.DATA.EXECUTION_STATUS["@attributes"].LOG_CATEGORY;
					} catch (e) {
						sExecFailureReason = "";
					}
					if (Utils.isEmptyObject(logObject)) {
						logObject.steps = [];
						var oFailedStepNode = {};
						if (sExecFailureReason === "LOGIN FAILURE") {
							// Specific to login failure case
							oFailedStepNode = Utils.getFailedNode("Login Failure");
							logObject.steps.push(oFailedStepNode);
						} else if (sExecFailureReason === "APPLICATION SERVER ERROR") {
							oFailedStepNode = Utils.getFailedNode("Application server Error");
							logObject.steps.push(oFailedStepNode);
						}
					}
					logurl = xmlJsonObj.START_LOG["@attributes"].URL;
					if (!additionalDetailsModel.getProperty("/Sdc")) {
						additionalDetailsModel.setProperty("/Sdc", xmlJsonObj.START_LOG["@attributes"].SDC);
					}
					if (!additionalDetailsModel.getProperty("/Rfc")) {
						additionalDetailsModel.setProperty("/Rfc", xmlJsonObj.START_LOG["@attributes"].TARGET_SYS);
					}
					if (!additionalDetailsModel.getProperty("/Browser")) {
						additionalDetailsModel.setProperty("/Browser", xmlJsonObj.START_LOG["@attributes"].BROWSER);
					}
					if (!additionalDetailsModel.getProperty("/Version")) {
						additionalDetailsModel.setProperty("/Version", xmlJsonObj.START_LOG["@attributes"].VERSION);
					}
					if (!additionalDetailsModel.getProperty("/Url")) {
						additionalDetailsModel.setProperty("/Url", xmlJsonObj.START_LOG["@attributes"].URL);
					}
					if (!additionalDetailsModel.getProperty("/ExeTimestamp")) {
						additionalDetailsModel.setProperty("/ExeTimestamp", xmlJsonObj.START_LOG["@attributes"].EXEC_TIMESTAMP);
					}
					additionalDetailsModel.setProperty("/Intents", xmlJsonObj.START_LOG.DATA.EXECUTION_STATUS["@attributes"].INTENTS);
					additionalDetailsModel.setProperty("/LogCategory", xmlJsonObj.START_LOG.DATA.EXECUTION_STATUS["@attributes"].LOG_CATEGORY);
					that.ODataHelper.callOData(that.getModel(), sLogMetadataURL, "GET")
						.then(function (oData) {
							additionalDetailsModel.setProperty("/TotalExecTime", oData.TotalExecTime);
							additionalDetailsModel.setProperty("/TotExecTimeJava", oData.TotExecTimeJava);
							additionalDetailsModel.setProperty("/AvgExecTimeJava", oData.AvgExecTimeJava);
							additionalDetailsModel.setProperty("/TotTimeNetwCalls", oData.TotTimeNetwCalls);
							additionalDetailsModel.setProperty("/TotTimeLoadingInd", oData.TotTimeLoadingInd);
							additionalDetailsModel.setProperty("/UserDefinedWaitTime", oData.UserDefinedWaitTime);
							additionalDetailsModel.setProperty("/ActualExecTime", oData.ActualExecTime);
							additionalDetailsModel.setProperty("/ActualAvgExecTime", oData.ActualAvgExecTime);
							additionalDetailsModel.setProperty("/TcExecType", oData.TcExecType);
						})
						.catch(function (oError) {
							jQuery.sap.log.error("Unable to display additional details for log: " + sLogNumber);
						});
					if (!that._oDialogLog) {
						that._oDialogLog = sap.ui.xmlfragment(
							"startv2appli.fragment.DisplayLogDetails",
							that
						);
						that.getView().addDependent(that._oDialogLog);
					}
					if (!that._oDialogLog.isOpen()) {
						that._oDialogLog.setModel(logModel, "logDetails");
						sap.ui.getCore().byId("displayLogDetails").setModel(additionalDetailsModel, "additionalDetails");
						that._oDialogLog.open();
						sap.ui.getCore().byId("logTableDetailspanel").setExpanded(true);
						that._oDialogLog.setBusy(false);
					}
				})
				.catch(function (oError) {
					jQuery.sap.log.error("Unable to display the log details for log: " + sLogNumber);
				});
		},
		handleLogClose: function () {
			this._oDialogLog.close();
			sap.ui.getCore().byId("displayLogDetails").setExpanded(false);
		},
		openInfoDialog: function (oEvent) {
			// Called on click on test case additional details
			var sTransportPackage, sTransportRequest, sSoftwareCompone, sSysRelease, recordedFrom;
			try {
				if (this.oAdditionalDetailsModel) {
					this.oAdditionalDetailsModel.setProperty("/mode", this.oViewModel.getProperty("/mode"));
					this.getView().setModel(this.oAdditionalDetailsModel, "oAdditionalDetailsModel");

					this.oAdditionalDetailsModelView = new JSONModel();
					this.oAdditionalDetailsModelView.setData(jQuery.extend(true, {}, this.oAdditionalDetailsModel.getData()));
					if (!this.oTCAdditionalDetailsDialog) {
						this.oTCAdditionalDetailsDialog = sap.ui.xmlfragment("startv2appli.fragment.testCaseAdditionalDetails", this);
					}
					this.getView().addDependent(that.oTCAdditionalDetailsDialog);
					this.oTCAdditionalDetailsDialog.open();
				} else {
					this.oDetailPage.setBusy(true);
					this.ODataHelper.callOData(this.getOwnerComponent().getModel(), "/Test_CaseSet(TestcaseName='" + this.sTestcaseName +
							"',Version='" + this.sTestcaseVersion + "')", "GET")
						.then(function (oData) {
							sTransportPackage = oData.TransportPkg === undefined ? that.oTestcaseData.TransportPkg : oData.TransportPkg;
							sTransportRequest = oData.TransportReq === undefined ? that.oTestcaseData.TransportReq : oData.TransportReq;
							sSoftwareCompone = oData.SoftwareCompone === undefined ? that.oTestcaseData.SoftwareCompone : oData.SoftwareCompone;
							sSysRelease = oData.SysRelease === undefined ? that.oTestcaseData.SysRelease : oData.SysRelease;
							recordedFrom = oData.RecordedFrom === "" ? "1" : oData.RecordedFrom;
							that.ODataHelper.callOData(that.getOwnerComponent().getModel(), "/AdditionalDetailsSet(TestcaseName='" + that.sTestcaseName +
								"',TestcaseVer='" + that.sTestcaseVersion +
								"')", "GET").then(function (data) {
								that.oDetailPage.setBusy(false);
								that.oAdditionalDetailsModel = new sap.ui.model.json.JSONModel();
								data.mode = that.oViewModel.getProperty("/mode");
								that.oAdditionalDetailsModel.setData(data);
								that.oAdditionalDetailsModel.setProperty("/transportPackage", sTransportPackage);
								that.oAdditionalDetailsModel.setProperty("/transportRequest", sTransportRequest);
								that.oAdditionalDetailsModel.setProperty("/SoftwareCompone", sSoftwareCompone);
								that.oAdditionalDetailsModel.setProperty("/SysRelease", sSysRelease);
								that.oAdditionalDetailsModel.setProperty("/RecordedFrom", recordedFrom);
								that.getView().setModel(that.oAdditionalDetailsModel, "oAdditionalDetailsModel");
								that.oAdditionalDetailsModelView = new JSONModel();
								that.oAdditionalDetailsModelView.setData(jQuery.extend(true, {}, that.oAdditionalDetailsModel.getData()));
								if (!that.oTCAdditionalDetailsDialog) {
									that.oTCAdditionalDetailsDialog = sap.ui.xmlfragment("startv2appli.fragment.testCaseAdditionalDetails", that);
								}
								that.getView().addDependent(that.oTCAdditionalDetailsDialog);
								that.oTCAdditionalDetailsDialog.open();
							}).catch(function (oError) {
								that.oDetailPage.setBusy(false);
								sap.m.MessageToast.show(that.Utils.getErrorMessage(oError));
							});
						}).catch(function (oError) {
							that.oDetailPage.setBusy(false);
							sap.m.MessageToast.show(that.Utils.getErrorMessage(oError));
						});
				}
			} catch (e) {
				jQuery.sap.log.error(e.message);
				this.oDetailPage.setBusy(false);
			}
		},
		closeTCInfoDialog: function (oEvent) {
			// Called when OK is clicked on Testcase Additional details
			var oAdditionalDetailsModel = this.oAdditionalDetailsModel;
			this.oTestcaseData.SoftwareCompone = this.oAdditionalDetailsModel.getData().SoftwareCompone;
			this.oTestcaseData.SysRelease = this.oAdditionalDetailsModel.getData().SysRelease;
			//	var sSoftwareCompone = sap.ui.getCore().byId("idsoftcomp").getValue();
			//	var sSysRelease = sap.ui.getCore().byId("idrel").getValue();
			/*	if (!sSoftwareCompone && sSysRelease) {
					MessageBox.error(this.resourceBundle.getText("XMSG_VALID_SOFTWARE_COMPONENT"));
					return;
				} else if (!sSysRelease && sSoftwareCompone) {
					MessageBox.error(this.resourceBundle.getText("XMSG_VALID_RELEASE"));
					return;
				}*/
			var sdc = oAdditionalDetailsModel.getProperty("/Sdc");
			var rfc = oAdditionalDetailsModel.getProperty("/Testsys");
			var url = oAdditionalDetailsModel.getProperty("/BaseUrl");
			var userTarget = oAdditionalDetailsModel.getProperty("/UserTarget");
			var mode = that.oViewModel.getProperty("/mode");
			if (mode === "edit" && (sdc === "" || rfc === "" || url === "")) {
				sap.m.MessageBox.error("SDC, RFC and URL can't be empty");
				return;
			}
			// sap.ui.getCore().byId("additionalDetailsurl").setValue(url);
			that.oTestcaseDetailsModel.setProperty("/systemData", sdc);
			that.oTestcaseDetailsModel.setProperty("/targetSystem", rfc);
			//createdsoftcomp = that.oTestcaseDetailsModel.getData().softwareComponent;
			//createdrelease = that.oTestcaseDetailsModel.getData().release;
			//that.oTestcaseDetailsModel.setProperty("/SoftwareCompone", sSoftwareCompone);
			//that.oTestcaseDetailsModel.setProperty("/SysRelease", sSysRelease);
			//that.oAdditionalDetailsModel.setProperty("/SoftwareCompone", sSoftwareCompone);
			//that.oAdditionalDetailsModel.setProperty("/SysRelease", sSysRelease);

			that.oTestcaseDetailsModel.setProperty("/urlVal", url);
			that.oTestcaseDetailsModel.setProperty("/userTarget", userTarget);
			// Deep copy to retain current settings
			if (!that.oAdditionalDetailsModelView) {
				that.oAdditionalDetailsModelView = new JSONModel();
			}
			that.oAdditionalDetailsModelView.setData(jQuery.extend(true, {}, that.oAdditionalDetailsModel.getData()));
			that.oTCAdditionalDetailsDialog.close();
			that.oTCAdditionalDetailsDialog.destroy();
			delete that.oTCAdditionalDetailsDialog;
		},
		cancelTCInfoDialog: function (oEvent) {
			// Called when Cancel is clicked on Testcase Additional details
			// Copy the View model into the edit model to discard current changes
			if (that.oAdditionalDetailsModelView && !Utils.isEmptyObject(that.oAdditionalDetailsModelView.getData())) {
				that.oAdditionalDetailsModel.setData(jQuery.extend(true, {}, that.oAdditionalDetailsModelView.getData()));
			}
			that.oTCAdditionalDetailsDialog.close();
			that.oTCAdditionalDetailsDialog.destroy();
			delete that.oTCAdditionalDetailsDialog;
		},

		displayKeyColumn: function (oEvent) {
			try {
				var splitApp = this.getView().getParent().getParent();
				var oTable;
				var oPath;
				var detailViewController = splitApp.getDetailPages()[0].getController();
				if (!this.oViewModel) {
					this.oViewModel = this.getViewModel();
				}
				var bEditMode = this.oViewModel.getProperty("/mode") === "edit" ? true : false;
				if (bEditMode) {
					oTable = this.oEditTable;
					oPath = oEvent.getSource().getBindingContext("activityListModelEdit").getObject();
				} else {
					oTable = this.oViewTable;
					oPath = oEvent.getSource().getBindingContext("activityListModel").getObject();
				}
				var sStepNo = oPath.Step_No;
				// var sStepNo = oEvent.getSource().getText();
				Utils.displayKeyColumn(sStepNo, detailViewController, undefined, oTable, this.oViewModel);
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		onViewCustomCode: function (oEvent) {
			var oActivityItem, oBindingContext, oCustomCodeModel, oTestcaseModel, oTestStep, oCustomCodeStep = {};
			var aTestSteps;
			var sPath, sModelName, sCode;
			var bEditMode;
			var iIndex;
			var oCustomCode = {};
			try {
				oCustomCodeModel = new JSONModel();
				oActivityItem = oEvent.getSource(); // The link on which click occured
				bEditMode = this.oViewModel.getProperty("/mode") === "edit" ? true : false;
				if (bEditMode) {
					sModelName = "activityListModelEdit";
				} else {
					sModelName = "activityListModel";
				}
				oBindingContext = oActivityItem.getBindingContext(sModelName);
				oTestcaseModel = oBindingContext.getModel();
				aTestSteps = oTestcaseModel.getData().activity;
				sPath = oBindingContext.getPath(); // To get on which row click was performed
				iIndex = parseInt(sPath.substring(sPath.lastIndexOf("/") + 1), 10);
				oTestStep = aTestSteps[iIndex];

				oCustomCode = this.mCustomCodeMap.get(oTestStep.name);
				if (!Utils.isEmptyObject(oCustomCode)) {
					sCode = oCustomCode.CodeLines;
					if (that.Utils.isBase64Encoded(sCode)) {
						sCode = atob(sCode);
					}
					oCustomCodeStep.status = oCustomCode.Status;
					oCustomCodeStep.code = sCode;
					oCustomCodeStep.methodDesc = oCustomCode.MethodDesc;
				}

				/*jQuery.each(that.aCustomCodeArray, function(iArrIndex, oCustomCode) {
					if (oCustomCode.StepNo + 1 === iStepNo) {
						// Read the properties
						sCode = oCustomCode.CodeLines;
						if (that.Utils.isBase64Encoded(sCode)) {
							sCode = atob(sCode);
						}
						oCustomCodeStep.status = oCustomCode.Status;
						oCustomCodeStep.code = sCode;
						oCustomCodeStep.methodDesc = oCustomCode.MethodDesc;
						// Break the loop by returning false
						return false;
					}
				});*/

				oCustomCodeModel.setData(oCustomCodeStep);
				if (!this.oCustomCodeDialog) {
					this.oCustomCodeDialog = sap.ui.xmlfragment(
						"startv2appli.fragment.CustomCodeWindow",
						this
					);
					this.oCustomCodeDialog.setModel(oCustomCodeModel, "customCodeStep");
				}
				this.oCustomCodeDialog.open();
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		/**
		 * Called to Edit the custom code in the testcase edit mode
		 */
		onEditCustomCode: function (oEvent) {
			var oActivityItem, oBindingContext, oTestcaseModel, oTestStep;
			var aTestSteps = [];
			var sPath, sModelName, sCode, sMethodDesc, sMethodId, sTestcaseId,
				sTestcaseUid, sMethodName, sUiTech = "04";
			var bEditMode;
			var iIndex, iStepNo, iStatus = 2;
			try {
				oActivityItem = oEvent.getSource(); // The link on which click occured
				bEditMode = this.oViewModel.getProperty("/mode") === "edit" ? true : false;
				if (bEditMode) {
					sModelName = "activityListModelEdit";
				} else {
					sModelName = "activityListModel";
				}
				oBindingContext = oActivityItem.getBindingContext(sModelName);
				oTestcaseModel = oBindingContext.getModel();
				aTestSteps = oTestcaseModel.getData().activity;
				sPath = oBindingContext.getPath(); // To get on which row click was performed
				iIndex = parseInt(sPath.substring(sPath.lastIndexOf("/") + 1), 10);
				oTestStep = aTestSteps[iIndex];
				iStepNo = oTestStep.Step_No;
				// sCode = oTeststepData.value;
				var oCustomCode = this.mCustomCodeEditMap.get(oTestStep.name);
				sCode = oCustomCode.CodeLines;
				sMethodDesc = oCustomCode.MethodDesc;
				sMethodId = oCustomCode.MethodId;
				sMethodName = oCustomCode.MethodName;
				sTestcaseId = oCustomCode.TestcaseId;
				sTestcaseUid = oCustomCode.TestcaseUid;
				iStatus = oCustomCode.Status;
				sUiTech = oCustomCode.UiTechnology;
				iCustomCodeInsertionStep = oCustomCode.StepNo;

				// Set the custom code mode to empty for Edit scenario
				sCustomCodeMode = "";
				/*jQuery.each(that.aCustomCodeEditArray, function(iArrIndex, oCustomCode) {
					if (oCustomCode.StepNo + 1 === iStepNo) {
						// Read the properties
						sCode = oCustomCode.CodeLines;
						sMethodDesc = oCustomCode.MethodDesc;
						sMethodId = oCustomCode.MethodId;
						sMethodName = oCustomCode.MethodName;
						sTestcaseId = oCustomCode.TestcaseId;
						sTestcaseUid = oCustomCode.TestcaseUid;
						iStatus = oCustomCode.Status;
						sUiTech = oCustomCode.UiTechnology;
						iCustomCodeInsertionStep = oCustomCode.StepNo;

						// Set the custom code mode to empty for Edit scenario
						sCustomCodeMode = "";

						// Break the loop by returning false
						return false;
					}
				});*/
				// Set the properties to the custom code edit model
				that.oCustomCodeEditModel.setProperty("/status", iStatus);
				if (that.Utils.isBase64Encoded(sCode)) {
					sCode = atob(sCode);
				}
				that.oCustomCodeEditModel.setProperty("/code", sCode);
				that.oCustomCodeEditModel.setProperty("/Flag", "");
				that.oCustomCodeEditModel.setProperty("/methodGUID", sMethodId);
				that.oCustomCodeEditModel.setProperty("/testcaseId", sTestcaseId);
				that.oCustomCodeEditModel.setProperty("/testcaseUId", sTestcaseUid);
				that.oCustomCodeEditModel.setProperty("/methodName", sMethodName);
				that.oCustomCodeEditModel.setProperty("/methodDesc", sMethodDesc);
				that.oCustomCodeEditModel.setProperty("/stepNo", iCustomCodeInsertionStep);
				that.oCustomCodeEditModel.setProperty("/uiTech", sUiTech);

				// Open the Edit Dialog for Custom code
				that.onCustomCodeEdit();
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		onCustomFragmentClose: function (oEvent) {
			this.oCustomCodeDialog.destroy();
			this.oCustomCodeDialog = null;
		},
		editTable: function (sXml) {
			var oStepData = this.XMLUtils.parseTCXML(sXml);
			this.oStepData = oStepData;
			var iActivityListSize;
			var oActivityModelEdit;
			var mCustomCodeEditMap = this.mCustomCodeEditMap;
			if (!oStepData.testStepsModel) {
				iActivityListSize = 0;
			} else {
				iActivityListSize = oStepData.testStepsModel.length;
			}
			if (iActivityListSize !== 0) {
				oActivityModelEdit = new JSONModel({
					"activity": oStepData.testStepsModel
				});
			} else {
				oActivityModelEdit = new JSONModel({
					"activity": []
				});
			}
			if (!this.oEditTable) {
				this.oEditTable = this.getView().byId("activityListEditTable");
			}
			this.oEditTable.setModel(oActivityModelEdit, "activityListModelEdit");
			// Update table title with actions count
			this.updateActionsCount(iActivityListSize);

			// Update custom code step numbers as well if required
			if (mCustomCodeEditMap.size > 0) {
				// Iterate over the steps and adjust step number
				jQuery.each(oStepData.testStepsModel, function (iIndex, oStep) {
					if (oStep.stepType === "USER_EXIT") {
						var oCustomCode = mCustomCodeEditMap.get(oStep.name);
						oCustomCode.StepNo = oStep.Step_No - 1;
						oCustomCode.modified = true;
					}
				});
			}
		},

		onDataChange: function (oEvent) {
			var oFieldModel = sap.ui.getCore().getModel("fieldModel");
			var bFieldDirty = oFieldModel.getProperty("/fieldDirty");
			if (!bFieldDirty) {
				oFieldModel.setProperty("/fieldDirty", true);
			}
			var oDataArr = this.getView().byId("activityListEditTable").getModel("activityListModelEdit").getData().activity;
			jQuery.sap.log.info(oDataArr);
		},
		onCustomCodeAdd: function (oEvent) {
			var oButton;
			var aSelectedRows;
			try {
				oButton = oEvent.getSource();
				aSelectedRows = this.oEditTable.getSelectedContexts();
				if (aSelectedRows.length === 0) {
					MessageBox.alert("Please select a row to insert custom code", {
						title: "Invalid Selection"
					});
				} else if (aSelectedRows.length > 1) {
					MessageBox.alert("Please select only one row to insert custom code", {
						title: "Invalid Selection"
					});
				} else {
					if (!this._customCodeActionSheet) {
						this._customCodeActionSheet = sap.ui.xmlfragment("startv2appli.fragment.CustomCodeInsertion", this);
					}
					this._customCodeActionSheet.openBy(oButton);
				}
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		addCustomCode: function (oEvent) {
			var sEventId;
			var aSelectedRows;
			var iStepNo;
			try {
				sEventId = oEvent.getSource().getId();
				aSelectedRows = this.oEditTable.getSelectedContexts();
				var sPath = aSelectedRows[0].getPath();
				iStepNo = parseInt(sPath.substring(sPath.lastIndexOf("/") + 1), 10);
				if (sEventId.indexOf("Below") !== -1) {
					++iStepNo;
				}
				iCustomCodeInsertionStep = iStepNo;
				if (!this._customCodeOptions) {
					this._customCodeOptions = sap.ui.xmlfragment("startv2appli.fragment.CustomCodeOptions", this);
					this._customCodeOptions.setModel(this.oCustomCodeOptionsModel, "customCodeOptions");
				}
				this._customCodeOptions.open();
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		onCustomCodeOptionSelect: function (oEvent) {
			var sLabel;
			try {
				jQuery.each(that.oCustomCodeOptionsModel.getData(), function (sParamLabel, bParamValue) {
					if (bParamValue) {
						sLabel = sParamLabel;
					}
				});
				this.onCustomCodeOptionCancel();
				switch (sLabel.toLowerCase()) {
				case "create":
					sCustomCodeMode = "create";
					this.onCustomCodeCreate();
					break;
				case "copy":
					sCustomCodeMode = "copy";
					this.onFindCustomCode();
					break;
				case "reuse":
					sCustomCodeMode = "reuse";
					this.onFindCustomCode();
					break;
				default:
					break;
				}
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		onCustomCodeOptionCancel: function (oEvent) {
			if (this._customCodeOptions.isOpen()) {
				this._customCodeOptions.close();
			}
		},
		onCustomCodeHelp: function (oEvent) {
			// Called when the help button is clicked in the custom code dialog
			if (!this._customCodeHelpDialog) {
				this._customCodeHelpDialog = sap.ui.xmlfragment("startv2appli.fragment.CustomCodeHelper", this);
				this._customCodeHelpDialog.setModel(this.oCustomCodeHelpModel, "customCodeHelpModel");
				this.getView().addDependent(this._customCodeHelpDialog);
			}
			this._customCodeHelpDialog.open();
		},
		onCustomCodeHelpSelect: function (oEvent) {
			var oCustomCodeHelpModel, oCustomCodeAPI, oCustomCodeEditModel;
			var aSelectedContexts = [],
				aCustomCodeAPIs;
			var sPath, sexample, sCode, sSelectedCode, sInsertionCodePoint = "handl.browser;",
				sNewLine = "\n";
			var iSelectedIndex;
			try {
				oCustomCodeEditModel = this.oCustomCodeEditModel;
				sCode = oCustomCodeEditModel.getProperty("/code");
				if (this.Utils.isBase64Encoded(sCode)) {
					sCode = atob(sCode);
				}
				aSelectedContexts = oEvent.getParameters("selectedContexts");
				oCustomCodeHelpModel = this.oCustomCodeHelpModel;
				aCustomCodeAPIs = oCustomCodeHelpModel.getData().code;
				jQuery.each(aSelectedContexts.selectedContexts, function (iIndex, oSelectedContext) {
					sPath = oSelectedContext.getPath();
					iSelectedIndex = parseInt(sPath.substring(sPath.lastIndexOf("/") + 1), 10);
					oCustomCodeAPI = aCustomCodeAPIs[iSelectedIndex];
					sSelectedCode = oCustomCodeAPI.code;
					sexample = oCustomCodeAPI.example;
					sCode = that.Utils.insertSubstring(sCode, sCode.search(sInsertionCodePoint) + sInsertionCodePoint.length,
						0, sNewLine + sexample + sNewLine + sSelectedCode + sNewLine);

				});
				oCustomCodeEditModel.setProperty("/code", sCode);
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		onCustomCodeEdit: function (oEvent) {
			var sFlag = "";
			// Should be called to open the custom code editor to write code
			if (!this._customCodeEditDialog) {
				this._customCodeEditDialog = sap.ui.xmlfragment("startv2appli.fragment.CustomCodeEditor", this);
				this._customCodeEditDialog.setModel(that.oCustomCodeEditModel, "customCodeEditModel");
				this.getView().addDependent(this._customCodeEditDialog);
			}
			// If Reuse is used, set the GUID
			// Check the custom code insertion mode
			// Flags: 
			// N - New
			// N - Copy
			// R - Reuse
			switch (sCustomCodeMode) {
			case "create":
				sFlag = "N";
				break;
			case "copy":
				sFlag = "N";
				break;
			case "reuse":
				sFlag = "R";
				break;
			default:
				sFlag = "";
				break;

			}
			this.oCustomCodeEditModel.setProperty("/Flag", sFlag);
			this._customCodeEditDialog.open();
		},
		_onCustomCodeChange: function (oEvent) {
			this.oCustomCodeEditModel.setProperty("/status", 2);
			this.oCustomCodeEditModel.setProperty("/modified", true);
		},
		/**
		 *  Function called when Create functionality is used to create custom code
		 * 
		 * */
		onCustomCodeCreate: function (oData) {
			// Load the custom code editor window with a sample template
			var sTestcaseUid = this.oTestcaseData.TestcaseId,
				sTestcaseId = "",
				sLocalUrl, sRootPath, sCustomCodeUri;
			var oManifestAppEntry = this.getOwnerComponent().getManifestEntry("sap.app");
			sRootPath = jQuery.sap.getModulePath("startv2appli");
			sCustomCodeUri = oManifestAppEntry.dataSources.customCodeEdit.uri;
			sLocalUrl = [sRootPath, sCustomCodeUri].join("/");
			this.oCustomCodeEditModel.loadData(sLocalUrl);
			this.oCustomCodeEditModel.attachRequestCompleted(function (oRequest) {
				if (that.Utils.isBase64Encoded(that.oCustomCodeEditModel.getProperty("/code"))) {
					that.oCustomCodeEditModel.setProperty("/code", atob(that.oCustomCodeEditModel.getProperty("/code")));
				}
				that.oCustomCodeEditModel.setProperty("/testcaseUId", sTestcaseUid);
				if (that.oTestcaseData.customCodeTcId) {
					sTestcaseId = that.oTestcaseData.customCodeTcId;
				}
				that.oCustomCodeEditModel.setProperty("/testcaseId", sTestcaseId);
				// Should be called to open the custom code editor
				that.onCustomCodeEdit();
			});

		},
		onCustomCodeSearch: function (oEvent) {
			// Used to implement search functionality
			// Determine the key of the icon tab filter to understand the search criteria
			var sSelectedKey, sUrl = "/CustomStepsSet";
			var aFilters = [];
			var sTestcaseName, sTestcaseVersion, sCustomCodeDescription;
			var bIsInvalidData = false;

			sSelectedKey = this.oCustomCodeSearchFilterModel.getProperty("/selectedKey");
			this._customCodeSearchDialog.setBusy(true);

			// Form search based on selection criteria
			switch (sSelectedKey) {
			case "testcaseDetails":
				sTestcaseName = this.oCustomCodeSearchFilterModel.getProperty("/testcaseName").toUpperCase();
				// Test case name validation
				var oNameValidationRegex = /^[\w]+$/gi;
				var bValid = oNameValidationRegex.test(sTestcaseName);
				if (!bValid) {
					bIsInvalidData = true;
					this.oCustomCodeSearchFilterModel.setProperty("/testcaseNameState", "Error");
					this.oCustomCodeSearchFilterModel.setProperty("/testcaseNameStateText",
						"Test case name cannot contain spaces or special characters");
				} else {
					bIsInvalidData = false;
					this.oCustomCodeSearchFilterModel.setProperty("/testcaseNameState", "None");
				}
				sTestcaseVersion = this.oCustomCodeSearchFilterModel.getProperty("/testcaseVersion");
				aFilters.push(new sap.ui.model.Filter("TestcaseName", sap.ui.model.FilterOperator.EQ, sTestcaseName));
				aFilters.push(new sap.ui.model.Filter("Version", sap.ui.model.FilterOperator.EQ, sTestcaseVersion));
				break;
			case "customCodeDetails":
				sCustomCodeDescription = this.oCustomCodeSearchFilterModel.getProperty("/customCodeDescription");
				aFilters.push(new sap.ui.model.Filter("MethodDesc", sap.ui.model.FilterOperator.EQ, sCustomCodeDescription));
				break;
			default:
				break;
			}

			// Perform the search based on the filters
			if (bIsInvalidData) {
				this._customCodeSearchDialog.setBusy(false);
				return;
			}
			this.ODataHelper.callOData(this.getModel(), sUrl, "GET", {
					filters: aFilters
				})
				.then(function (oData) {
					that._customCodeSearchDialog.setBusy(false);
					that.oCustomCodeSearchModel.setData(oData);
				})
				.catch(function (oError) {
					var sResponseMessage = that.Utils.getErrorMessage(oError);
					jQuery.sap.log.error(sResponseMessage);
					that._customCodeSearchDialog.setBusy(false);
				});

		},
		onFindCustomCode: function (oEvent) {
			// Used to search for a custom code using TCname/version or custom code description
			if (!this._customCodeSearchDialog) {
				this._customCodeSearchDialog = sap.ui.xmlfragment("customCodeSearch", "startv2appli.fragment.CustomCodeSearch", this);
				this._customCodeSearchDialog.setModel(this.oCustomCodeSearchModel, "customCodeSearchModel");
				this._customCodeSearchDialog.setModel(this.oCustomCodeSearchFilterModel, "customCodeSearchFilterModel");
				this.getView().addDependent(this._customCodeSearchDialog);
			}
			this._customCodeSearchDialog.open();
		},
		onSelectCustomCode: function (oEvent) {
			jQuery.sap.log.info("Clicked OK button");
			var oCustomCodeResultsTable;
			var oSelectedItem;
			var oBindingContext, oCustomCodeData, oCustomCodeJSON;
			var sCustomCodeXML, sCustomCodeDescription, sCustomCodeGUID, sCustomCodeLines,
				sTestcaseUid, sTestcaseId = "",
				sCurrentTestcaseUid;
			var iCustomCodeStatus;

			try {
				sCurrentTestcaseUid = this.oTestcaseData.TestcaseId;
				// Find the selected item
				oCustomCodeResultsTable = sap.ui.core.Fragment.byId("customCodeSearch", "customCodeSelectionTable");
				if (!oCustomCodeResultsTable) {
					jQuery.sap.log.error("Table ID incorrect");
					return;
				}
				oSelectedItem = oCustomCodeResultsTable.getSelectedItem();
				if (!oSelectedItem) {
					sap.m.MessageBox.error("Select a custom code to insert");
					return;
				}
				// jQuery.sap.log.info(oSelectedItem);

				if (this._customCodeSearchDialog.isOpen()) {
					this._customCodeSearchDialog.close();
				}
				// Get the custom code corresponding to the selected item
				oBindingContext = oSelectedItem.getBindingContext("customCodeSearchModel");
				oCustomCodeData = oBindingContext.getObject();
				sCustomCodeXML = oCustomCodeData.CodeLines;
				sCustomCodeDescription = oCustomCodeData.MethodDesc;
				sCustomCodeGUID = oCustomCodeData.MethodId;
				iCustomCodeStatus = oCustomCodeData.Status;
				sTestcaseUid = oCustomCodeData.TestcaseUid;
				if (this.oTestcaseData.customCodeTcId) {
					sTestcaseId = this.oTestcaseData.customCodeTcId;
				}

				if (sCustomCodeMode === "reuse" && sCurrentTestcaseUid === sTestcaseUid) {
					MessageBox.error("Reuse of custom code from same test case is not supported!");
					oCustomCodeResultsTable.removeSelections();
					return;
				}

				// The custom code is stored in XML format in the ABAP DB
				// Hence parse it and convert it to JSON for ease of processing
				oCustomCodeJSON = this.XMLUtils.parseCustomCodeXML(sCustomCodeXML);

				// The custom code is contained in oCustomCodeJSON.customCodeLines
				sCustomCodeLines = oCustomCodeJSON.customCodeLines;

				// Set the model and open the editor window
				this.oCustomCodeEditModel.setProperty("/code", sCustomCodeLines);
				this.oCustomCodeEditModel.setProperty("/methodDesc", sCustomCodeDescription);
				this.oCustomCodeEditModel.setProperty("/status", iCustomCodeStatus);
				this.oCustomCodeEditModel.setProperty("/testcaseId", sTestcaseId);
				this.oCustomCodeEditModel.setProperty("/testcaseUId", sCurrentTestcaseUid);

				if (sCustomCodeMode === "reuse") {
					// Set the GUID in case of reuse
					this.oCustomCodeEditModel.setProperty("/methodGUID", sCustomCodeGUID);
				} else {
					// Else set to empty so that it's not persisted
					this.oCustomCodeEditModel.setProperty("/methodGUID", "");
				}
				// Clear the models
				oCustomCodeResultsTable.removeSelections();
				this._clearCustomCodeSearch();
				this.onCustomCodeEdit();

			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		onCancelCustomCodeSelection: function (oEvent) {
			var oCustomCodeResultsTable = sap.ui.getCore().byId("customCodeSelectionTable");
			if (oCustomCodeResultsTable) {
				oCustomCodeResultsTable.removeSelections();
			}
			if (this._customCodeSearchDialog) {
				this._customCodeSearchDialog.close();
			}
			this._clearCustomCodeSearch();
		},
		_onCCSearchTabSelect: function (oEvent) {
			// Clear the model when the tab selection changes
			// Known bug: clears the results when click occurs on the same tab
			this._clearCustomCodeSearch();
		},
		_clearCustomCodeSearch: function () {
			if (this.oCustomCodeSearchModel) {
				this.oCustomCodeSearchModel.setData({
					results: []
				});
			}
			if (this.oCustomCodeSearchFilterModel) {
				this.oCustomCodeSearchFilterModel.setProperty("/testcaseName", "");
				this.oCustomCodeSearchFilterModel.setProperty("/testcaseNameState", "None");
				this.oCustomCodeSearchFilterModel.setProperty("/testcaseVersion", "");
				this.oCustomCodeSearchFilterModel.setProperty("/testcaseVersionState", "None");
				this.oCustomCodeSearchFilterModel.setProperty("/customCodeDescription", "");
			}
		},
		onMoveStep: function (oEvent) {
			var aSelectedRows;
			aSelectedRows = this.oEditTable.getSelectedContexts();
			if (aSelectedRows.length < 1) {
				sap.m.MessageBox.alert("Please select a step to move", {
					title: "Invalid Selection"
				});
				return;
			} else if (aSelectedRows.length > 1) {
				sap.m.MessageBox.alert("Please select only one step", {
					title: "Invalid Selection"
				});
				return;
			}
			if (!this.oMoveStep) {
				this.oMoveStep = sap.ui.xmlfragment("startv2appli.fragment.moveStep", this);
				this.oMoveStep.setModel(this.oMoveStepModel, "moveStepModel");
				this.getView().addDependent(this.oMoveStep);
			}
			if (!this.oMoveStep.isOpen()) {
				this.oMoveStepModel.setProperty("/value", "");
				this.oMoveStepModel.setProperty("/state", "None");
				this.oMoveStep.open();
			}
		},
		onSaveMoveStep: function (oEvent) {

			that.oMoveStep.setBusy(true);
			var oActivityModel;
			var oStepsArray;
			var moveStepNo = that.oEditTable.getSelectedContexts()[0].getProperty("Step_No");
			var moveToStepNo = this.oMoveStepModel.getProperty("/value");
			var oCustomCode = {};
			// var aCustomCodeEditArray = that.aCustomCodeEditArray;
			// var iCustomCodeLength = aCustomCodeEditArray.length;
			var mCustomCodeEditMap = this.mCustomCodeEditMap;
			var regexDigits = /^\d+$/;
			if (!regexDigits.test(moveToStepNo) || moveToStepNo < 1 || moveToStepNo > that.oEditTable.getAggregation("items").length) {
				that.oMoveStepModel.setProperty("/state", "Error");
				that.oMoveStep.setBusy(false);
				return;
			} else {
				that.oMoveStepModel.setProperty("/state", "None");
			}

			oActivityModel = that.oEditTable.getModel("activityListModelEdit");
			oStepsArray = oActivityModel.getProperty("/activity");
			var original = oStepsArray[moveStepNo - 1];
			original.Step_No = parseInt(moveToStepNo, 10);
			var i;
			if (moveStepNo > moveToStepNo) {
				for (i = moveStepNo - 1; i >= moveToStepNo; i--) {
					oStepsArray[i] = oStepsArray[i - 1];

					/*if (oStepsArray[i].stepType === "USER_EXIT") {
						// Increment the step number in custom code array as well
						for (j = 0; j < iCustomCodeLength; ++j) {
							if (aCustomCodeEditArray[j].StepNo + 1 === i) {
								aCustomCodeEditArray[j].StepNo++;
								aCustomCodeEditArray[j].modified = true;
								break;
							}
						}
					}*/
					oStepsArray[i].Step_No++;
					if (oStepsArray[i].stepType === "USER_EXIT") {
						oCustomCode = mCustomCodeEditMap.get(oStepsArray[i].name);

						if (oCustomCode !== undefined) {
							oCustomCode.StepNo = oStepsArray[i].Step_No - 1;
							oCustomCode.modified = true;
						}
					}
				}
			} else {
				for (i = moveStepNo; i < moveToStepNo; i++) {
					oStepsArray[i - 1] = oStepsArray[i];
					/*if (oStepsArray[i].stepType === "USER_EXIT") {
						// Increment the step number in custom code array as well
						for (j = 0; j < iCustomCodeLength; ++j) {
							if (aCustomCodeEditArray[j].StepNo + 1 === i) {
								aCustomCodeEditArray[j].StepNo--;
								aCustomCodeEditArray[j].modified = true;
								break;
							}
						}
					}*/
					oStepsArray[i].Step_No--;
					if (oStepsArray[i].stepType === "USER_EXIT") {
						oCustomCode = mCustomCodeEditMap.get(oStepsArray[i].name);

						if (oCustomCode !== undefined) {
							oCustomCode.StepNo = oStepsArray[i].Step_No - 1;
							oCustomCode.modified = true;
						}
					}
				}
			}
			oStepsArray[moveToStepNo - 1] = original;
			if (original.stepType === "USER_EXIT") {
				oCustomCode = mCustomCodeEditMap.get(original.name);

				if (oCustomCode !== undefined) {
					oCustomCode.StepNo = original.Step_No - 1;
					oCustomCode.modified = true;
				}
			}
			oActivityModel.setProperty("/activity", oStepsArray);
			that.oMoveStep.setBusy(false);
			that.oMoveStep.close();
			sap.m.MessageToast.show("Moved successfully");

		},
		onCloseMoveStep: function (oEvent) {
			this.oMoveStep.close();
		},

		/*changeScreenshot: function(oEvent) {
			that._oScreenshotModel.setBusy(true);
			var nextStep, currentStep, loop = true;
			var buttonId = oEvent.getSource().getId();
			currentStep = parseInt(that.oLastLogModel.getProperty("/activeStep"));
			if (buttonId.includes("next")) {
				nextStep = currentStep + 1;
				while (loop) {
					if (nextStep === that.oLastLogModel.getData().steps.length + 1) {
						nextStep = 1;
					}
					if (that.oLastLogModel.getData().steps[nextStep - 1].screenshot === true) {
						break;
					} else {
						nextStep++;
					}
				}
			} else {
				nextStep = currentStep - 1;
				while (loop) {
					if (nextStep === 0) {
						nextStep = that.oLastLogModel.getData().steps.length;
					}
					if (that.oLastLogModel.getData().steps[nextStep - 1].screenshot === true) {
						break;
					} else {
						nextStep--;
					}
				}
			}
			if (nextStep === currentStep) {
				sap.m.MessageToast.show("Only one screenshot is present for the given log number");
				that._oScreenshotModel.setBusy(false);
				return;
			}
			var sStepNo = nextStep;
			that.oLastLogModel.setProperty("/activeStep", sStepNo);
			if (that.oLastLogModel.getProperty("/steps")[sStepNo - 1].src !== undefined) {
				var oModel = new sap.ui.model.json.JSONModel();
				var screenShotData = that.oLastLogModel.getProperty("/steps")[sStepNo - 1].src;
				oModel.setData({
					src: "data:image/png;base64," + screenShotData,
					activeStep: sStepNo
				});
				that._oScreenshotModel.setBusy(false);
				that._oScreenshotModel.setModel(oModel, "screenshotModel");
				return;
			}

			var sLogNumber = this.getView().byId("displayLastLogDetails").getModel("logDetailsModel").getProperty("/Lognr");
			var oLogNumberFilter = new sap.ui.model.Filter("Lognr", sap.ui.model.FilterOperator.EQ, sLogNumber);
			var oStepNumberFilter = new sap.ui.model.Filter("StepName", sap.ui.model.FilterOperator.EQ, "STEP_" + sStepNo);
			var sUrl = "/SnapshotsSet";

			this.ODataHelper.callOData(this.getOwnerComponent().getModel(), sUrl, "GET", {
					filters: [oLogNumberFilter, oStepNumberFilter]
				}).then(function(oData) {
					var oModel = new sap.ui.model.json.JSONModel();
					var screenShotData = oData.results[0].Snapshot;
					if (screenShotData.length === 0) {
						sap.m.MessageToast.show("No Screenshot available");
					}
					that.oLastLogModel.getProperty("/steps")[sStepNo - 1].src = screenShotData;
					oModel.setData({
						src: "data:image/png;base64," + screenShotData,
						activeStep: sStepNo
					});
					that._oScreenshotModel.setBusy(false);
					that._oScreenshotModel.setModel(oModel, "screenshotModel");
				})
				.catch(function(oError) {
					var sResponseMessage = that.Utils.getErrorMessage(oError);
					sap.m.MessageToast.show(sResponseMessage);
					that._oScreenshotModel.setBusy(false);
				});

		},*/
		onViewAllScreenshotsAndDetails: function (oEvent) {
			if (!this.allScreenshotsDetailsDialog) {
				this.allScreenshotsDetailsDialog = sap.ui.xmlfragment("allScreenshotsDetailsDialog",
					"startv2appli.fragment.allScreenshotsDetailsDialog", this);
				this.getView().addDependent(this.allScreenshotsDetailsDialog);
			}
			that.allScreenshotsDetailsDialog.open();
			that.allScreenshotsDetailsDialog.setBusy(true);
			that.onViewAllScreenshots(oEvent);

		},
		onViewAllScreenshots: function (oEvent) {
			if (that.oLastLogModel.getProperty("/Status") === "Not Triggered") {
				that.allScreenshotsDetailsDialog.setBusy(false);
				sap.m.MessageToast.show("No screenshots present. Execution has not been triggered yet for given test case");
				return;
			}
			this.oDetailPage.setBusy(true);
			var sStepNo = 1;
			while (sStepNo <= that.oLastLogModel.getData().steps.length && that.oLastLogModel.getData().steps[sStepNo - 1].screenshot ===
				false) {
				sStepNo++;
			}
			if (sStepNo > that.oLastLogModel.getData().steps.length) {
				that.allScreenshotsDetailsDialog.setBusy(false);
				sap.m.MessageToast.show("No screenshot present for the given log number");
				this.oDetailPage.setBusy(false);
				return;
			}
			var sLogNumber = this.getView().byId("displayLastLogDetails").getModel("logDetailsModel").getProperty("/Lognr");
			var oLogNumberFilter = new sap.ui.model.Filter("Lognr", sap.ui.model.FilterOperator.EQ, sLogNumber);
			//var oStepNumberFilter = new sap.ui.model.Filter("StepName", sap.ui.model.FilterOperator.EQ, "STEP_" + sStepNo);
			var sUrl = "/SnapshotsSet";
			if (oEvent.getSource().getId().indexOf("-stepScreenShots-") !== -1) {
				sStepNo = oEvent.getSource().getParent().getCells()[0].getText();
			} else if (that.oLastLogModel.getProperty("/steps")[0].stepNo === "0") {
				sStepNo = 0;
			}

			that.oLastLogModel.setProperty("/activeStep", sStepNo);
			var oStepNumberFilter = new sap.ui.model.Filter("StepName", sap.ui.model.FilterOperator.EQ, "STEP_" + sStepNo);
			this.ODataHelper.callOData(this.getOwnerComponent().getModel(), sUrl, "GET", {
					filters: [oLogNumberFilter, oStepNumberFilter]
				}).then(function (oData) {
					var oModel = new sap.ui.model.json.JSONModel();
					var screenShotData = oData.results[0].Snapshot;
					if (screenShotData.length === 0) {
						sap.m.MessageToast.show("No Screenshot available");
					}
					var iStepNo = Number(sStepNo);
					if (iStepNo === 0) {
						// Login failure cases
						iStepNo = 1;
					}
					that.oLastLogModel.getProperty("/steps")[iStepNo - 1].src = screenShotData;
					var oErrorDetailsModel = new sap.ui.model.json.JSONModel();
					oErrorDetailsModel.setProperty("/error", that.oLastLogModel.getProperty("/steps")[iStepNo - 1].error);
					oErrorDetailsModel.setProperty("/l1Reason", that.oLastLogModel.getProperty("/steps")[iStepNo - 1].l1Reason);
					oErrorDetailsModel.setProperty("/info", that.oLastLogModel.getProperty("/steps")[iStepNo - 1].info);
					oErrorDetailsModel.setProperty("/warning", that.oLastLogModel.getProperty("/steps")[iStepNo - 1].warning);
					oModel.setData({
						src: "data:image/png;base64," + screenShotData,
						activeStep: sStepNo
					});
					// set screenshot and open the dialog, to avoid older screenshots to appear
					that.allScreenshotsDetailsDialog.setBusy(false);
					that.getView().setModel(oModel, "allScreenshotsModel");
					that.getView().setModel(oErrorDetailsModel, "getLogDataModel");
					that.oDetailPage.setBusy(false);
				})
				.catch(function (oError) {
					that.allScreenshotsDetailsDialog.setBusy(false);
					var sResponseMessage = that.Utils.getErrorMessage(oError);
					that.oDetailPage.setBusy(false);
					sap.m.MessageToast.show(sResponseMessage);
				});
		},

		loadNextScreenshot: function (oEvent) {
			this.allScreenshotsDetailsDialog.setBusy(true);
			var nextStep, currentStep, loop = true;
			var buttonId = oEvent.getSource().getId();
			currentStep = Number(that.oLastLogModel.getProperty("/activeStep"));
			if (isNaN(currentStep)) {
				sap.m.MessageToast.show("No screenshot present for the given log number");
				that.allScreenshotsDetailsDialog.setBusy(false);
				return;
			}
			if (currentStep === 0) {
				sap.m.MessageToast.show("Only one screenshot is present for the given log number");
				that.allScreenshotsDetailsDialog.setBusy(false);
				return;
			}
			if (buttonId.indexOf("next") !== -1) {
				nextStep = currentStep + 1;
				while (loop) {
					if (nextStep === that.oLastLogModel.getData().steps.length + 1) {
						nextStep = 1;
					}
					if (that.oLastLogModel.getData().steps[nextStep - 1].screenshot === true) {
						break;
					} else {
						nextStep++;
					}
				}
			} else {
				nextStep = currentStep;
				if (currentStep !== 0) {
					nextStep = currentStep - 1;
				}
				while (loop) {
					if (nextStep < 0 || isNaN(nextStep)) {
						break;
					}
					if (nextStep === 0) {
						nextStep = that.oLastLogModel.getData().steps.length;
					}
					if (that.oLastLogModel.getData().steps[nextStep - 1].screenshot === true) {
						break;
					} else {
						nextStep--;
					}
				}
			}
			if (nextStep === currentStep) {
				sap.m.MessageToast.show("Only one screenshot is present for the given log number");
				that.allScreenshotsDetailsDialog.setBusy(false);
				return;
			}
			var sStepNo = nextStep;
			that.oLastLogModel.setProperty("/activeStep", sStepNo);
			if (that.oLastLogModel.getProperty("/steps")[sStepNo - 1].src !== undefined) {
				var oModel = new sap.ui.model.json.JSONModel();
				var screenShotData = that.oLastLogModel.getProperty("/steps")[sStepNo - 1].src;
				oModel.setData({
					src: "data:image/png;base64," + screenShotData,
					activeStep: sStepNo
				});
				var oErrorDetailsModel = new sap.ui.model.json.JSONModel();
				oErrorDetailsModel.setProperty("/error", that.oLastLogModel.getProperty("/steps")[sStepNo - 1].error);
				oErrorDetailsModel.setProperty("/l1Reason", that.oLastLogModel.getProperty("/steps")[sStepNo - 1].l1Reason);
				oErrorDetailsModel.setProperty("/info", that.oLastLogModel.getProperty("/steps")[sStepNo - 1].info);
				oErrorDetailsModel.setProperty("/warning", that.oLastLogModel.getProperty("/steps")[sStepNo - 1].warning);
				that.allScreenshotsDetailsDialog.setBusy(false);
				//that.allScreenshotsDialog.setBusy(false);
				//that.allScreenshotsDialog.setModel(oModel, "allScreenshotsModel");
				that.getView().setModel(oModel, "allScreenshotsModel");
				that.getView().setModel(oErrorDetailsModel, "getLogDataModel");
				return;
			}

			var sLogNumber = this.getView().byId("displayLastLogDetails").getModel("logDetailsModel").getProperty("/Lognr");
			var oLogNumberFilter = new sap.ui.model.Filter("Lognr", sap.ui.model.FilterOperator.EQ, sLogNumber);
			var oStepNumberFilter = new sap.ui.model.Filter("StepName", sap.ui.model.FilterOperator.EQ, "STEP_" + sStepNo);
			var sUrl = "/SnapshotsSet";

			this.ODataHelper.callOData(this.getOwnerComponent().getModel(), sUrl, "GET", {
					filters: [oLogNumberFilter, oStepNumberFilter]
				}).then(function (oData) {
					var oModel = new sap.ui.model.json.JSONModel();
					var screenShotData = oData.results[0].Snapshot;
					if (screenShotData.length === 0) {
						sap.m.MessageToast.show("No Screenshot available");
					}
					that.oLastLogModel.getProperty("/steps")[sStepNo - 1].src = screenShotData;
					oModel.setData({
						src: "data:image/png;base64," + screenShotData,
						activeStep: sStepNo
					});
					var oErrorDetailsModel = new sap.ui.model.json.JSONModel();
					oErrorDetailsModel.setProperty("/error", that.oLastLogModel.getProperty("/steps")[sStepNo - 1].error);
					oErrorDetailsModel.setProperty("/l1Reason", that.oLastLogModel.getProperty("/steps")[sStepNo - 1].l1Reason);
					oErrorDetailsModel.setProperty("/info", that.oLastLogModel.getProperty("/steps")[sStepNo - 1].info);
					oErrorDetailsModel.setProperty("/warning", that.oLastLogModel.getProperty("/steps")[sStepNo - 1].warning);
					//that.allScreenshotsDialog.setBusy(false);
					//that.allScreenshotsDialog.setModel(oModel, "allScreenshotsModel");
					that.getView().setModel(oErrorDetailsModel, "getLogDataModel");
					//that.allScreenshotsDialog.setBusy(false);
					//that.allScreenshotsDialog.setModel(oModel, "allScreenshotsModel");
					that.getView().setModel(oModel, "allScreenshotsModel");
					that.allScreenshotsDetailsDialog.setBusy(false);
				})
				.catch(function (oError) {
					var sResponseMessage = that.Utils.getErrorMessage(oError);
					that.allScreenshotsDetailsDialog.setBusy(false);
					sap.m.MessageToast.show(sResponseMessage);
					//that.allScreenshotsDialog.setBusy(false);
				});

		},

		onCloseAllScreenshots: function () {
			//this.allScreenshotsDialog.close();
			this.allScreenshotsDetailsDialog.close();
			this.oDetailPage.setBusy(false);
			that.allScreenshotsDetailsDialog.destroy();
			that.allScreenshotsDetailsDialog = null;
			this.clearModel(this.getView().getModel("allScreenshotsModel"));
		},

		onTestcaseTypeSelect: function (oEvent) {
			var sIndex = oEvent.getParameter("selectedIndex");
			switch (sIndex) {
			case 0:
				sap.ui.getCore().getModel("tcCreateModel").setProperty("/testcaseType", "Record");
				sap.ui.getCore().getModel("tcCreateModel").setProperty("/isCRMWebUI", "");
				break;
			case 1:
				sap.ui.getCore().getModel("tcCreateModel").setProperty("/testcaseType", "Record");
				sap.ui.getCore().getModel("tcCreateModel").setProperty("/isCRMWebUI", "X");
				break;
			case 2:
				sap.ui.getCore().getModel("tcCreateModel").setProperty("/testcaseType", "Manual");
				sap.ui.getCore().getModel("tcCreateModel").setProperty("/isCRMWebUI", "");
				break;
			case 3:
				sap.ui.getCore().getModel("tcCreateModel").setProperty("/testcaseType", "NonStart");
				break;
			}
		},

		onManualTestcase: function () {
			var that = this;
			try {
				var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
				var oSaveData = {};
				var sUrl = oTestCaseCreationModel.getProperty("/url");
				if (!sUrl) {
					sUrl = oTestCaseCreationModel.getProperty("/sUrlTgtSystem");
				}
				var sSdc = oTestCaseCreationModel.getProperty("/sdc");
				var sTargetsystem = oTestCaseCreationModel.getProperty("/rfc");
				var aUrlParams = oTestCaseCreationModel.getProperty("/urlParam");
				jQuery.each(aUrlParams, function (iIndex, oParameter) {
					var sParamName = oParameter.TestplanName === undefined ? "" : oParameter.TestplanName;
					var sParamValue = oParameter.urlvalue === undefined ? "" : oParameter.urlvalue;
					if (sParamName === "TESTINGMODE" && sParamValue === "") {
						// Do not add empty TESTINGMODE params
					} else {
						aUrlParams = aUrlParams.concat(sParamName).concat("=").concat(sParamValue);
					}
					if (iIndex < aUrlParams.length - 1) {
						aUrlParams = aUrlParams.concat("&");
					}
				});
				var oManualStepsArr = [];
				aUrlParams = btoa(aUrlParams);
				var sVariantXml = this.XMLUtils.formXML(oManualStepsArr, sUrl, "", "04", "");
				var sRecXml = btoa(encodeURIComponent(sVariantXml));
				var oOriginalTcName = "";
				var oOriginalTcVersion = "";
				/*if (!oSelectedItem) {
					oSelectedItem = this.oMasterList.getItems()[0];
				}*/
				oOriginalTcName = this.sTestcaseName;
				oOriginalTcVersion = this.sTestcaseVersion;
				oSaveData.RecXml = sRecXml;
				oSaveData.TestcaseName = oOriginalTcName;
				oSaveData.TestcaseVersion = oOriginalTcVersion;
				oSaveData.mode = "new";
				oSaveData.sdc = sSdc;
				oSaveData.targetSystem = sTargetsystem;
				that.getRouter().navTo("saveTestcase", {
					type: "Create",
					flagId: "true"
				}, true);
				jQuery.sap.delayedCall(1000, this, function () {
					that.oEventBus.publish("startv2appli.controller.saveTestcase", "onNavigateAfterRecord", oSaveData);
				});
				this.getView().setModel(null, "manualSteps");
				// this.onCancelAddManual();
				if (this._oCreateDialog1) {
					// var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
					// this.clearModel(oTestCaseCreationModel);
					this._oCreateDialog1.destroy();
					this._oCreateDialog1 = null;
					this._oStepData = null;
					if (this.sdcHelpDialog) {
						this.sdcHelpDialog.destroy();
						this.sdcHelpDialog = null;
					}
				}
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},

		onNonStartTestcase: function () {
			var that = this;
			if (this._oCreateDialog1.isOpen()) {
				this._oCreateDialog1.close();
			}
			try {
				var oManualStep = new JSONModel({
					"action": "Field",
					"stepDisplayType": "Input",
					"UITech": "04",
					"nonStart": "X",
					"groupName": ""
				});
				var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
				var oSaveData = {};
				var sUrl = oTestCaseCreationModel.getProperty("/url");
				if (!sUrl) {
					sUrl = oTestCaseCreationModel.getProperty("/sUrlTgtSystem");
				}
				var sSdc = oTestCaseCreationModel.getProperty("/sdc");
				var sTargetsystem = oTestCaseCreationModel.getProperty("/rfc");
				// sUrl = btoa(sUrl); //url encoded to base64
				var aUrlParams = oTestCaseCreationModel.getProperty("/urlParam");
				jQuery.each(aUrlParams, function (iIndex, oParameter) {
					var sParamName = oParameter.TestplanName === undefined ? "" : oParameter.TestplanName;
					var sParamValue = oParameter.urlvalue === undefined ? "" : oParameter.urlvalue;
					if (sParamName === "TESTINGMODE" && sParamValue === "") {
						// Do not add empty TESTINGMODE params
					} else {
						aUrlParams = aUrlParams.concat(sParamName).concat("=").concat(sParamValue);
					}
					if (iIndex < aUrlParams.length - 1) {
						aUrlParams = aUrlParams.concat("&");
					}
				});
				var oManualStepsArr = [];
				oManualStepsArr.push(oManualStep.getData());
				aUrlParams = btoa(aUrlParams);
				var sVariantXml = this.XMLUtils.formXML(oManualStepsArr, sUrl, "", "04", "");
				var sRecXml = btoa(encodeURIComponent(sVariantXml));
				//	var oSelectedItem = this.oMasterList.getSelectedItem();
				var oOriginalTcName = "";
				var oOriginalTcVersion = "";
				/*	if (!oSelectedItem) {
						oSelectedItem = this.oMasterList.getItems()[0];
					}*/

				oOriginalTcName = this.sTestcaseName;
				oOriginalTcVersion = this.sTestcaseVersion;

				oSaveData.RecXml = sRecXml;
				oSaveData.TestcaseName = oOriginalTcName;
				oSaveData.TestcaseVersion = oOriginalTcVersion;
				oSaveData.mode = "new";
				oSaveData.sdc = sSdc;
				oSaveData.targetSystem = sTargetsystem;
				// sap.m.MessageToast.show("Recording Done");
				that.getRouter().navTo("saveTestcase", {
					type: "Create"
				}, true);
				jQuery.sap.delayedCall(1000, this, function () {
					that.oEventBus.publish("startv2appli.controller.saveTestcase", "onNavigateAfterRecord", oSaveData);
				});
				// sap.m.MessageToast.show("Step Added successfully");
				this.getView().setModel(null, "manualSteps");
				if (this._oCreateDialog1) {
					this._oCreateDialog1.destroy();
					this._oCreateDialog1 = null;
					this._oStepData = null;
					if (this.sdcHelpDialog) {
						this.sdcHelpDialog.destroy();
						this.sdcHelpDialog = null;
					}
					if (this.sdcHelpDialog2) {
						this.sdcHelpDialog2.destroy();
						this.sdcHelpDialog2 = null;
					}
				}
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},

		_onActivateDeactivateCustomCode: function (oEvent) {
			var oSource = oEvent.getSource();
			var sLabel = oSource.getTooltip(),
				sCode, sResponse;
			var iStatus = 2;
			var oValidationPayload = {},
				oResponse;
			this.oCustomCodeEditModel.setProperty("/modified", true);
			sCode = this.oCustomCodeEditModel.getProperty("/code");
			var methodDesc = this.oCustomCodeEditModel.getProperty("/methodDesc");
			var testcaseUId = this.oCustomCodeEditModel.getProperty("/testcaseUId");
			var methodName = this.oCustomCodeEditModel.getProperty("/methodName");
		//	var Flag = this.oCustomCodeEditModel.getProperty("/Flag");
			if (!this.Utils.isBase64Encoded(sCode)) {
				sCode = btoa(sCode);
			}
			oValidationPayload.CodeLines = sCode;
			oValidationPayload.MethodDesc = methodDesc;
			oValidationPayload.TestcaseUid = testcaseUId;
			oValidationPayload.MethodName = methodName;
		//	oValidationPayload.Flag = Flag;
			switch (sLabel) {
			case "Activate":
				that._customCodeEditDialog.setBusy(true);
				that.getModel().setUseBatch(false);
				that.getModel().create("/CustomStepsSet", oValidationPayload, {
					success: function (oData) {
						that.getModel().setUseBatch(true);
						that._customCodeEditDialog.setBusy(false);
						sResponse = oData.ResError;
						if (that.Utils.isJSON(sResponse)) {
							oResponse = $.parseJSON(sResponse);
							if (oResponse.status === "true") {
								iStatus = 1;
							} else {
								iStatus = 2;
								MessageBox.error(oResponse.info);
							}
						}
						that.oCustomCodeEditModel.setProperty("/status", iStatus);
					},
					error: function (oError) {
						iStatus = 2;
						that.getModel().setUseBatch(true);
						that._customCodeEditDialog.setBusy(false);
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						MessageBox.error(sResponseMessage);
						jQuery.sap.log.error(sResponseMessage);
						that.oCustomCodeEditModel.setProperty("/status", iStatus);
					}
				});

				break;
			case "Deactivate":
				that.oCustomCodeEditModel.setProperty("/status", iStatus);
				break;
			default:
				break;
			}

		},
		/**
		 * Called on press of OK button on Fragment CustomCodeEditor
		 * 
		 * @param {Object} oEvent - Event that triggered the function call - Normally the OK button mentioned above
		 * 
		 * */
		_onCustomCodeEditConfirm: function (oEvent) {
			var oCustomCodeObject = {},
				oCustomCodeNode, oEditModel;
			var aStepsArray;
			var iStepsLength, iCustomCodeStatus;
			var sTestcaseUid, sTestcaseId, sMethodId, sUrl, sMethodName, sFlag, sMethodDesc,
				sTestcaseName, sTestcaseVersion, sUiTechnology;
			var bModified = false,
				bSameDescError = false;
			// var aCustomCodeArray = that.aCustomCodeEditArray;

			oCustomCodeObject.StepNo = iCustomCodeInsertionStep;
			oCustomCodeObject.code = this.oCustomCodeEditModel.getProperty("/code");
			sMethodId = this.oCustomCodeEditModel.getProperty("/methodGUID");
			sMethodName = this.oCustomCodeEditModel.getProperty("/methodName");
			sTestcaseId = this.oCustomCodeEditModel.getProperty("/testcaseId");
			sTestcaseUid = this.oCustomCodeEditModel.getProperty("/testcaseUId");
			sFlag = this.oCustomCodeEditModel.getProperty("/Flag");
			sMethodDesc = this.oCustomCodeEditModel.getProperty("/methodDesc");
			iCustomCodeStatus = this.oCustomCodeEditModel.getProperty("/status");
			bModified = this.oCustomCodeEditModel.getProperty("/modified");

			sTestcaseName = this.oTestcaseData.TestcaseName;
			sTestcaseVersion = this.oTestcaseData.Version;
			sUiTechnology = this.oTestcaseData.UiTechnology;

			/**
			 * Helper method to insert custom code
			 * Also performs a GET request to get the mandatory parameters
			 * 
			 * */

			function insertCustomCode() {

				that._customCodeEditDialog.setBusy(true);
				if (!sTestcaseId) {
					sTestcaseId = "";
				}
				if (!sTestcaseUid) {
					sTestcaseUid = "";
				}
				// Following validation is required only for insertion case
				if (sFlag) {
					// If the method description is the same as of a different method in the same testcase, show an error
					that.mCustomCodeEditMap.forEach(function (oCustomCode, sKey, mMap) {
						if (oCustomCode.MethodDesc === sMethodDesc) {
							bSameDescError = true;
					
						}
					
					});
				/*	jQuery.each(that.mCustomCodeEditMap, function(sKey, oCustomCode) {
						if (oCustomCode.MethodDesc === sMethodDesc) {
							bSameDescError = true;
							return false; // Break from the loop
						}
					});*/
					/*jQuery.each(aCustomCodeArray, function(iArrIndex, oCustomCode) {
						if (oCustomCode.MethodDesc === sMethodDesc) {
							bSameDescError = true;
							return false; // Break from the loop
						}
					});*/
				}

				if (bSameDescError) {
					that._customCodeEditDialog.setBusy(false);
					MessageBox.error("Same Custom code description already existing in Testcase");
					return;
				}
				
				// Perform a GET request to get the TestcaseId, MethodId and MethodName for this custom code
				sUrl = "/CustomStepsSet(TestcaseUid='" + sTestcaseUid + "',TestcaseId='" + sTestcaseId + "',MethodId='" + sMethodId +
					"',UiTechnology='" + sUiTechnology + "')";
				that.ODataHelper.callOData(that.getModel(), sUrl, "GET")
					.then(function (oData) {
						sMethodId = oData.MethodId;
						if (!sMethodName) {
							sMethodName = oData.MethodName;
							if (!sMethodName) {
								sMethodName = "Method_" + sMethodId;
							}
						}
						if (!oData.MethodName) {
							oData.MethodName = sMethodName;
						}
						if (!sTestcaseId) {
							sTestcaseId = oData.TestcaseId;
						}
						if (sTestcaseId) {
							that.oTestcaseData.customCodeTcId = sTestcaseId;
						}
						oData.Flag = sFlag;
						oData.MethodDesc = sMethodDesc;
						oData.Status = iCustomCodeStatus;
						if (!oData.TestcaseName) {
							oData.TestcaseName = sTestcaseName;
						}
						if (oData.Version === "00000000") {
							oData.Version = sTestcaseVersion;
						}
						if (!oData.UiTechnology) {
							oData.UiTechnology = sUiTechnology;
						}
						// Always encode to Base64 in the customcode array
						if (!that.Utils.isBase64Encoded(oCustomCodeObject.code)) {
							oData.CodeLines = btoa(oCustomCodeObject.code);
						} else {
							oData.CodeLines = oCustomCodeObject.code;
						}

						// Set the modified flag
						oData.modified = bModified;

						// iCustomCodeInsertionStep contains the step number of edited step or the insertion point according to the scenario
						oData.StepNo = iCustomCodeInsertionStep;
						delete oData.__metadata;
						if (!sFlag) {
							// Edit scenario
							// Don't update step number
							// Update the element in the array and don't insert a new step

							if (bModified) {
								var oCustomCode = that.mCustomCodeEditMap.get(sMethodId);
								if (!Utils.isEmptyObject(oCustomCode)) {
									oCustomCode.CodeLines = oData.CodeLines;
									oCustomCode.MethodDesc = oData.MethodDesc;
									oCustomCode.Status = oData.Status;
									oCustomCode.modified = oData.modified;
									that.mCustomCodeEditMap.set(sMethodId, oCustomCode);
								}
								/*jQuery.each(aCustomCodeArray, function(iArrIndex, oCustomCode) {
									if (oCustomCode.StepNo === oData.StepNo) {
										oCustomCode.CodeLines = oData.CodeLines;
										oCustomCode.MethodDesc = oData.MethodDesc;
										oCustomCode.Status = oData.Status;
										oCustomCode.modified = oData.modified;
										aCustomCodeArray[iArrIndex] = oCustomCode;
										return false;
									}
								});*/
							}

						} else {
							// Insertion scenario
							// that.aCustomCodeEditArray.push(oData);
							that.mCustomCodeEditMap.set(sMethodId, oData);
							oCustomCodeObject.methodID = sMethodId;
							oCustomCodeObject.methodName = sMethodName;
							oCustomCodeNode = that.Utils.getCustomCodeJSONNode(oCustomCodeObject);
							jQuery.sap.log.info(JSON.stringify(oCustomCodeNode));
							oEditModel = that.oEditTable.getModel("activityListModelEdit");
							aStepsArray = oEditModel.getProperty("/activity");
							aStepsArray.splice(iCustomCodeInsertionStep, 0, oCustomCodeNode);
							iStepsLength = aStepsArray.length;
							for (var i = iCustomCodeInsertionStep + 1; i < iStepsLength; ++i) {
								// var aCustomCodeEditArray = that.aCustomCodeEditArray;
								// var iCustomCodeLength = aCustomCodeEditArray.length;
								if (aStepsArray[i].stepType === "USER_EXIT") {
									// Increment the step number in custom code array as well
									that.mCustomCodeEditMap.get(aStepsArray[i].name).StepNo = i;
									that.mCustomCodeEditMap.get(aStepsArray[i].name).modified = true;
									/*for (var j = 0; j < iCustomCodeLength; ++j) {
										if (aCustomCodeEditArray[j].StepNo + 1 === i) {
											aCustomCodeEditArray[j].StepNo++;
											aCustomCodeEditArray[j].modified = true;
											break;
										}
									}*/
								}
								aStepsArray[i].Step_No++;
							}
							oEditModel.setProperty("/activity", aStepsArray);
							// Update table title with actions count
							that.updateActionsCount(aStepsArray.length);
						}
						that._customCodeEditDialog.setBusy(false);
						that._customCodeEditDialog.close();
					}).catch(function (oError) {
						that._customCodeEditDialog.setBusy(false);
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						jQuery.sap.log.error(sResponseMessage);
					});
			}

			if (iCustomCodeStatus === 2) {
				MessageBox.confirm("Code is inactive and will not be executed. Continue?", {
					title: "Continue",
					onClose: function (oAction) {
						if (oAction === MessageBox.Action.OK) {
							insertCustomCode();
						}
					}
				});
			} else {
				insertCustomCode();
			}

		},
		/**
		 * Called when Cancel is clicked on the fragment CustomCodeEditor
		 * 
		 * @param {Object} oEvent - Event that triggered this call - Normally the Cancel button
		 * 
		 * */
		_onCustomCodeEditCancel: function (oEvent) {
			if (this._customCodeEditDialog) {
				this._customCodeEditDialog.close();
			}
			// If the dialog is cancelled, no edit has taken place
			this.oCustomCodeEditModel.setProperty("/modified", false);
		},

		handleLinkPress: function (evt) {
			//	sap.ui.getCore().getModel("additionalDetails");
			window.open(logurl);
		},

		handleLinkPress2: function (evt) {
			//	sap.ui.getCore().getModel("additionalDetails");
			window.open(logurl_additional);
		},
		handleLinkadditionaldetPress: function (evt) {
			//	sap.ui.getCore().getModel("additionalDetails");
			window.open(evt.getSource().getProperty("text"));
		},

		// onHelp: function(oEvent) {
		// 	if (!this._onHelpDialog) {
		// 		this._onHelpDialog = sap.ui.xmlfragment("startv2appli.fragment.help", this);
		// 	}
		// 	this._onHelpDialog.open();
		// },

		onHelp: function (oEVent) {
			var sUrl = "";
			if (location.origin.indexOf("webide") !== -1) {
				sUrl = "https://ldcisal.wdf.sap.corp:44326/sap/bc/ui5_ui5/sap/START_WIKI/STARTWiki/index.html";
			} else {
				sUrl = location.origin + "/sap/bc/ui5_ui5/sap/START_WIKI/STARTWiki/index.html";
			}
			window.open(sUrl);
		},

		onCloseHelp: function (oEvent) {
			this._onHelpDialog.close();
		},

		onCustomizeViewTable: function (oEvent) {
			this._oTPC.openDialog();
		},

		updateActionsCount: function (count) {
			var oView = this.getView();
			var oViewActivityTableTitle = oView.byId("idViewActivityTable");
			var oEditActivityTableTitle = oView.byId("idEditActivityTable");
			var oTitleWithCount = this.resourceBundle.getText("XTIT_ACTIVITY_TABLE_KEYWORDS", count.toString());
			oViewActivityTableTitle.setText(oTitleWithCount);
			oEditActivityTableTitle.setText(oTitleWithCount);
		},

		updateLogStepsCount: function (count) {
			var oView = this.getView();
			var oLogTableTitle = oView.byId("idLogTitle");
			var oTitleWithCount = this.resourceBundle.getText("XTIT_ACTIVITY_TABLE_KEYWORDS", count.toString());
			oLogTableTitle.setText(oTitleWithCount);
		},

		updateAnalyticsLogCount: function (count) {
			var oView = this.getView();
			var oLogTableTitle = oView.byId("idLogHistoryTitle");
			var oTitleWithCount = this.resourceBundle.getText("XTXT_HISTORY", count.toString());
			oLogTableTitle.setText(oTitleWithCount);
		},

		versionDataDetails: function (oEvent) {
			if (this.oIconTabBar.getSelectedKey() === "VersionData") {
				var VersionManagementModel = new JSONModel();
				this.getView().byId("versiondataTable").setBusy(true);
				this.getOwnerComponent().getModel().read("/CompRelSet", {
					filters: [new sap.ui.model.Filter("TestcaseName", sap.ui.model.FilterOperator.EQ, this.sTestcaseName),
						new sap.ui.model.Filter("Version", sap.ui.model.FilterOperator.EQ, this.sTestcaseVersion)
					],
					async: true,
					success: function (oData, oResponse) {
						/*if (that.oversionmngtEditflag) {
							//that.getView().setBusy(false);
							that.oversionmngtModelEdit.setData(oData);
						}*/
						that.getView().byId("versiondataTable").setBusy(false);
						VersionManagementModel.setData(oData);
						that.versmngtdata = oData.results;
						that.oEditTable.setModel(VersionManagementModel, "VersionManagementModel");
						that.oDetailPage.setModel(VersionManagementModel, "VersionManagementModel");
						that.getView().byId("editversiondataTable").getModel("VersionManagementModel").setData(oData);
						that.getView().byId("editversiondataTable").getBinding("rows").refresh(true);
						//that.oEditTable.getModel("VersionManagementModel").setData(oData);
						//that.oEditTable.getBinding("items").refresh(true);
						//that.getView().setBusy(false);
						that.getView().byId("idsoftwareComponent").setText(that.resourceBundle.getText("XTIT_ACTIVITY_TABLE_KEYWORDS_VIEW", oData.results
							.length.toString()));
						that.getView().byId("versiondataTable").setVisibleRowCount(oData.results.length);
						that.getView().byId("editversiondataTable").setVisibleRowCount(oData.results.length);

					},
					error: function (oData, oResponse) {
						that.getView().byId("versiondataTable").setBusy(false);
						sap.m.MessageToast.show(that.Utils.getErrorMessage(oData));
					}
				});
			}

		},

		addSoftwarecomponentParameters: function (scverformula, relverFormula, splevelverFormula) {
			this.versionmngtchange = true;
			var oTable = this.getView().byId("editversiondataTable");
			this.versionmangtdata = this.oEditTable.getModel("activityListModelEdit").getProperty("/activity");
			this.compitems = Object.keys(oTable.getModel("VersionManagementModel").getData().results).map(function (e) {
				return oTable.getModel("VersionManagementModel").getData().results[e];
			});
			oTable.getModel("VersionManagementModel").getData().results[this.compitems.length] = {
				"TestcaseName": "",
				"Version": "",
				"Component": scverformula,
				"Release": relverFormula,
				"Relevance": "",
				"SpLevel": splevelverFormula,
				"EmptyTabFlag": false,
				"EndFlag": ""
			};

			oTable.getBinding("rows").refresh(true);
			var oModelsoftwarecompadd = oTable.getBinding("rows").oList;
			var oModelsoftwarecompmodel = new sap.ui.model.json.JSONModel();
			oModelsoftwarecompmodel.setData({
				"results": oModelsoftwarecompadd
			});
			oTable.setModel(oModelsoftwarecompmodel, "VersionManagementModel");
			oTable.setVisibleRowCount(oModelsoftwarecompadd.length);
		},

		deleteSoftwarecomponentParameters: function () {
			this.versionmngtchange = true;
			this._oModel = this.getOwnerComponent().getModel();
			var oActivityListEditTable = this.getView().byId("editversiondataTable");
			this.versionmangtdata = this.oEditTable.getModel("activityListModelEdit").getProperty("/activity");
			var selectedRows = oActivityListEditTable.getSelectedIndices();
			/*var itemsinTable = this.getView().byId("editversiondataTable").getModel("VersionManagementModel").getData().results.length;
			if(itemsinTable === 1){
					sap.m.MessageBox.error(this.resourceBundle.getText("MSG_DEL_VER_PARAMETERS"), {
					onClose: null,
					styleClass: "",
					initialFocus: null,
					textDirection: sap.ui.core.TextDirection.Inherit
				});
				oActivityListEditTable.removeSelections();
				return;
			}*/
			if (selectedRows.length === 0) {
				MessageBox.error("No items selected");
				return;
			}

			var itemArray = Object.keys(oActivityListEditTable.getModel("VersionManagementModel").getData().results).map(function (e) {
				return oActivityListEditTable.getModel("VersionManagementModel").getData().results[e];
			});

			for (var selectedRow = selectedRows.length - 1; selectedRow >= 0; selectedRow--) {
				itemArray.splice(selectedRows[selectedRow], 1);
			}
			oActivityListEditTable.getModel("VersionManagementModel").setData({
				"results": itemArray
			});
			oActivityListEditTable.clearSelection();
			this.getView().byId("editversiondataTable").setVisibleRowCount(itemArray.length);
			oActivityListEditTable.getBinding("rows").refresh(true);
		},

		versiondataHandleSave: function () {
			var operation = {};
			this.saveOps = [];
			this.oMdlForSave = new sap.ui.model.odata.ODataModel("/sap/opu/odata/sap/START_SRV");
			//	var oTestDetails = this.getView().getModel("testcaseDetailsModel") === undefined ? "" : this.getView().getModel("testcaseDetailsModel");
			var versionModel = this.getView().byId("editversiondataTable").getModel("VersionManagementModel");
			var versionData = null;
			if (versionModel) {
				versionData = versionModel.getData();
			}
			var oTable = this.getView().byId("editversiondataTable");
			//	if (oTestDetails === "" || versionData) {
			if (this.versionmngtchange) {
				this.versionmngtchange = false;
			}
			this._oStepData = JSON.parse(JSON.stringify(oTable.getModel("VersionManagementModel").getData().results));
			if (this._oStepData.length === 0) {
				this._oStepData = {
					"TestcaseName": this.sTestcaseName,
					"Version": this.sTestcaseVersion,
					"EmptyTabFlag": true,
					"EndFlag": true

				};
				operation = this.oMdlForSave.createBatchOperation("/CompRelSet", "POST", this._oStepData, {
					groupId: "SaveBatch"
				});
				this.saveOps.push(operation);
				this.onchangeVersionDatavalues();
			} else {
				for (var i = 0; i < this._oStepData.length; i++) {
					var oSTARTScriptsInProcess = this._oStepData[i];
					oSTARTScriptsInProcess.TestcaseName = this.sTestcaseName;
					oSTARTScriptsInProcess.Version = this.sTestcaseVersion;
					oSTARTScriptsInProcess.Relevance = this.getView().byId("editversiondataTable").getRows()[i].getCells()[0].getSelectedKey();
					if ((i + 1) === this._oStepData.length) {
						oSTARTScriptsInProcess.EndFlag = true;
					} else {
						oSTARTScriptsInProcess.EndFlag = false;
					}
					operation = this.oMdlForSave.createBatchOperation("/CompRelSet", "POST", this._oStepData[i], {
						groupId: "SaveBatch"
					});
					this.saveOps.push(operation);
				}
				this.onchangeVersionDatavalues(this._oStepData);
			}
		},

		onchangeVersionDatavalues: function (data) {
			this._oModel = this.getOwnerComponent().getModel();
			this.oMdlForSave = new sap.ui.model.odata.ODataModel("/sap/opu/odata/sap/START_SRV");
			this.oMdlForSave.addBatchChangeOperations(this.saveOps);
			this.oMdlForSave.submitBatch(
				function (oData, oResponse, aErrorResponses) {
					that.versionDataDetails();
				},
				function (oError) {
					// that.getView().setBusy(false);
				});
		},

		addsoftwareCompValuedialog: function (oEvent) {
			if (!this._oValueHelpversiondata) {
				this._oValueHelpversiondata = sap.ui.xmlfragment("sdcid_version", "startv2appli.fragment.VersionManagementSCdialog", this);
			}
			jQuery.sap.syncStyleClass("sapUiSizeCompact", this.getView(), this._oValueHelpversiondata);
			this.getView().addDependent(this._oValueHelpversiondata);
			that._oValueHelpversiondata.open();
			that._oValueHelpversiondata.setBusy(true);
			var oTestDetails = this.getView().getModel("versiondatamngtModel");
			var sSdc = "";
			sSdc = oTestDetails.getProperty("/sdc");
			sTargetSystem = oTestDetails.getProperty("/rfc");
			that.getOwnerComponent().getModel().read("/CompRelSet", {
				filters: [new sap.ui.model.Filter("Sdc", sap.ui.model.FilterOperator.EQ, sSdc),
					new sap.ui.model.Filter("Testsystem", sap.ui.model.FilterOperator.EQ, sTargetSystem)
				],
				async: true,
				success: function (data) {
					var value = [];
					value = data.results;
					var oJSONModel = new sap.ui.model.json.JSONModel();
					oJSONModel.setData({
						version: value
					});
					that.getView().setModel(oJSONModel, "versionData");
					var oModelList = new sap.ui.model.json.JSONModel();
					var verdatamodel = that.getView().getModel("versionData").getData();
					oModelList.setData(verdatamodel);
					oModelList.setSizeLimit(9999);
					that._oValueHelpversiondata.setModel(oModelList, "versionData");
					that._oValueHelpversiondata.setBusy(false);
				},
				error: function (oError) {
					sap.m.MessageToast.show(that.Utils.getErrorMessage(oError));
					that._oValueHelpversiondata.setBusy(false);
				}
			});
		},

		versionmngtaddRow: function (oEvent) {
			var swfield = sap.ui.core.Fragment.byId("swdialogid", "swversionmngt").getValue();
			var rfcfield = sap.ui.core.Fragment.byId("swdialogid", "rfcversionmngt").getValue();
			if (swfield === "" || rfcfield === "") {
				MessageBox.error("Please enter all mandatory fields");
				return;
			}
			this._oCreateDialogvermngt.close();
			this._oCreateDialogvermngt.destroy();
			this._oCreateDialogvermngt = null;
			/*var scformula = oEvent.getParameter("selectedItem").getProperty("title");
			var relFormula = oEvent.getParameter("selectedItem").getAttributes()[0].getProperty("text");
			var splevelFormula = oEvent.getParameter("selectedItem").getAttributes()[1].getProperty("text");*/
			this.addSoftwarecomponentParameters(this.scformula, this.relFormula, this.splevelFormula);
		},

		versionmngtClose: function (oEvent) {
			this._oCreateDialogvermngt.close();
			this._oCreateDialogvermngt.destroy();
			this._oCreateDialogvermngt = null;
		},

		autoLoginInfoCRM: function (oEvent) {
			MessageBox.information("Auto Login for CRM is not supported");
		},

		SoftCompInfo: function (oEvent) {
			MessageBox.information("Software Component Information");
		},

		/**
		 * Adds a new row in the variant table
		 * @memberof startv2appli.controller.Detail
		 * @param {sap.ui.base.Event} oEvent - The event that triggered this function
		 * @author I330888
		 */
		onCreateVariant: function (oEvent) {
			var oVariantsEditData = this.oVariantsEditTable.getModel().getProperty("/");
			var oNewRow = JSON.parse(JSON.stringify(oVariantsEditData.rows[0]));
			for (var i = 0, len = oVariantsEditData.columns.length; i < len; i++) {
				if (oVariantsEditData.columns[i].toUpperCase() === "EXECUTE") {
					oNewRow.SEL_EXEC = false;
				} else {
					oNewRow[oVariantsEditData.columns[i]] = "";
				}
			}
			oVariantsEditData.rows.push(oNewRow);
			this.oVariantsEditTable.getModel().setProperty("/", oVariantsEditData);
			this._updateVariantsCount(oVariantsEditData.rows.length);

			sap.m.MessageToast.show(this.resourceBundle.getText("XMSG_NEW_ROW_VARIANT"));

		},
		createLATVariants: function (selectedLanguages) {

			var oVariantsEditData = this.oVariantsEditTable.getModel().getProperty("/");
			if (oVariantsEditData.columns.indexOf("SAPLANGUAGE") === -1) {
				oVariantsEditData.columns.push("SAPLANGUAGE");
				for (var i = 0; i < oVariantsEditData.rows.length; i++) {
					if (oVariantsEditData.rows[i]["NAME"] === "ECATTDEFAULT") {
						oVariantsEditData.rows[i]["SAPLANGUAGE"] = "EN";
						oVariantsEditData.rows[i]["DESCRIPTION"] = "Default Variant - For EN Language";
					} else {
						oVariantsEditData.rows[i]["SAPLANGUAGE"] = "";
					}
				}
			}
			for (var j = 0; j < selectedLanguages.length; j++) {
				var oNewRow = JSON.parse(JSON.stringify(oVariantsEditData.rows[0]));
				for (var k = 0; k < oVariantsEditData.columns.length; k++) {

					if (oVariantsEditData.columns[k].toUpperCase() === "EXECUTE") {
						oNewRow.SEL_EXEC = false;
					} else if (oVariantsEditData.columns[k].toUpperCase() === "NAME") {
						oNewRow.NAME = "VAR_" + selectedLanguages[j];
					} else if (oVariantsEditData.columns[k].toUpperCase() === "SAPLANGUAGE") {
						oNewRow.SAPLANGUAGE = selectedLanguages[j];
					} else if (oVariantsEditData.columns[k].toUpperCase() === "DESCRIPTION") {
						oNewRow.DESCRIPTION = "Variant for " + selectedLanguages[j] + " language";
					} else if (oVariantsEditData.columns[k].toUpperCase() !== "I_DTS_VERSION") {
						oNewRow[oVariantsEditData.columns[k]] = "";
					}

				}
				oVariantsEditData.rows.push(oNewRow);

			}

			this.oVariantsEditTable.getModel().setProperty("/", oVariantsEditData);
			this._updateVariantsCount(oVariantsEditData.rows.length);
			that.oIconTabBar.setSelectedKey("Variants");

			sap.m.MessageToast.show(this.resourceBundle.getText("XMSG_NEW_LANG_VARIANT"));

		},

		/**
		 * Deletes the selected rows in the variant table
		 * @memberof startv2appli.controller.Detail
		 * @param {sap.ui.base.Event} oEvent - The event that triggered this function
		 * @author I330888
		 */
		onDeleteVariant: function (oEvent) {
			that = this;
			var aSelectedRows;
			try {
				var oVariantsEditData = this.oVariantsEditTable.getModel().getProperty("/");
				aSelectedRows = this.oVariantsEditTable.getSelectedContexts();
				if (aSelectedRows.length < 1) {
					sap.m.MessageBox.alert(this.resourceBundle.getText("XMSG_NO_SELECTION"), {
						title: "Invalid Selection"
					});
					return;
				}

				if (aSelectedRows.length === 1 && aSelectedRows[0].getPath().split("/")[2] === "0") {
					sap.m.MessageBox.alert(this.resourceBundle.getText("XMSG_DELETE_DEFAULT_VARIANT"), {
						title: "Delete Variants"
					});
					return;
				}

				var _deleteVariant = function (oAction, lastIndex) {
					if (oAction === sap.m.MessageBox.Action.OK) {
						for (var i = aSelectedRows.length - 1; i >= lastIndex; i--) {
							var index = aSelectedRows[i].getPath().split("/")[2];
							oVariantsEditData.rows.splice(index, 1);
						}
						that.oVariantsEditTable.getModel().setProperty("/", oVariantsEditData);
						that.oVariantsEditTable.removeSelections();
						that._updateVariantsCount(oVariantsEditData.rows.length);
						sap.m.MessageToast.show(that.resourceBundle.getText("XMSG_DELETE_ROW_VARIANT"));
					}
				};

				if (aSelectedRows[0].getPath().split("/")[2] === "0") {
					sap.m.MessageBox.confirm(this.resourceBundle.getText("XMSG_DELETE_MULTIPLE_VARIANT"), {
						title: "Delete Variants",
						onClose: function (oAction) {
							_deleteVariant(oAction, 1);
						}
					});
					return;
				}

				sap.m.MessageBox.confirm(this.resourceBundle.getText("XMSG_DELETE_CONFIRM_VARIANT"), {
					title: "Delete Variants",
					onClose: function (oAction) {
						_deleteVariant(oAction, 0);
					}
				});
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},

		/**
		 * Binds the variant data to view variants table
		 * @memberof startv2appli.controller.Detail
		 * @param {Object} oVariantsViewTable - The instance of the variants View Table
		 * @param {Array} aVariantData - The variant data
		 * @author I330888
		 */
		_bindVariantsViewTable: function (oVariantsViewTable, aVariantData) {
			that = this;
			var oVariantsViewModel = new sap.ui.model.json.JSONModel();
			var aVariantsViewData = jQuery.extend(true, [], aVariantData);
			oVariantsViewModel.setData({
				columns: Object.keys(aVariantsViewData[0]),
				rows: aVariantsViewData
			});
			oVariantsViewModel.getData().columns[0] = "EXECUTE";
			oVariantsViewTable.setModel(oVariantsViewModel);

			oVariantsViewTable.bindAggregation("columns", "/columns", function (index, context) {
				return new sap.m.Column({
					header: new sap.m.Label({
						text: context.getObject()
					})
				});
			});

			oVariantsViewTable.bindItems("/rows", function (index, context) {
				var oVariantRow = context.getObject();
				var tableRow = new sap.m.ColumnListItem();

				for (var key in oVariantRow) {
					if (key.toUpperCase() === "SEL_EXEC") {
						tableRow.addCell(
							new sap.m.Switch({
								enabled: false,
								state: {
									path: "SEL_EXEC",
									formatter: that.formatter.setExecutionStateVariants
								}
							}));
					} else {
						tableRow.addCell(
							new sap.m.Text({
								text: "{" + key + "}"
							}));
					}
				}
				tableRow.setVAlign("Middle");
				return tableRow;
			});
		},

		/**
		 * Binds the variant data to edit variants table
		 * @memberof startv2appli.controller.Detail
		 * @param {Object} oVariantsEditTable - The instance of the variants Edit Table
		 * @param {Array} aVariantData - The variant data
		 * @author I330888
		 */
		_bindVariantsEditTable: function (oVariantsEditTable, aVariantData) {
			that = this;
			var oVariantsEditModel = new sap.ui.model.json.JSONModel();
			var aVariantsEditData = jQuery.extend(true, [], aVariantData);
			oVariantsEditModel.setData({
				columns: Object.keys(aVariantsEditData[0]),
				rows: aVariantsEditData
			});
			oVariantsEditModel.getData().columns[0] = "EXECUTE";
			oVariantsEditTable.setModel(oVariantsEditModel);

			oVariantsEditTable.bindAggregation("columns", "/columns", function (index, context) {
				return new sap.m.Column({
					header: new sap.m.Label({
						text: context.getObject()
					})
				});
			});

			oVariantsEditTable.bindItems("/rows", function (index, context) {
				var oVariantRow = context.getObject();
				var tableRow = new sap.m.ColumnListItem();

				for (var key in oVariantRow) {
					if (key.toUpperCase() === "SEL_EXEC") {
						tableRow.addCell(
							new sap.m.Switch({
								enabled: true,
								state: {
									path: "SEL_EXEC",
									formatter: that.formatter.setExecutionStateVariants
								},
								change: that.onSetExecuteVariants
							}));
					} else {
						var rowNo = context.getPath().split("/")[2];
						if (oVariantRow.NAME === "ECATTDEFAULT" && rowNo === "0") {
							tableRow.addCell(
								new sap.m.Input({
									value: "{" + key + "}",
									enabled: false
								}));
						} else {
							tableRow.addCell(
								new sap.m.Input({
									value: "{" + key + "}"
								}));
						}
					}
				}
				tableRow.setVAlign("Middle");
				return tableRow;
			});
		},

		/**
		 * Checks if there are empty names or double definition of any name
		 * @memberof startv2appli.controller.Detail
		 * @param {Object} oVariantData - The event that triggered this function
		 * @return {Boolean} - Returns true in case everything is ok
		 * @author I330888
		 */
		_checkNamesVariants: function (oVariantData) {
			var rows = oVariantData.rows;
			var names = new Set();
			for (var i = 0, len = rows.length; i < len; i++) {
				if (rows[i].NAME.trim() === "") {
					return false;
				}
				var name = rows[i].NAME.trim().toUpperCase();
				if (names.has(name)) {
					this.doubleNamesVariants = name;
					return false;
				} else {
					names.add(name);
				}
			}
			return true;
		},

		/**
		 * Updates the variant count in the view table and edit table for variants
		 * @memberof startv2appli.controller.Detail
		 * @param {Integer} count - Count of the variant rows
		 * @author I330888
		 */
		_updateVariantsCount: function (count) {
			var oView = this.getView();
			var oVariantViewTableTitle = oView.byId("variantsViewTableTitle");
			var oVariantEditTableTitle = oView.byId("variantsEditTableTitle");
			var sTitleWithCount = this.resourceBundle.getText("XTIT_VARIANTS_TABLE_KEYWORDS", count);
			oVariantViewTableTitle.setText(sTitleWithCount);
			oVariantEditTableTitle.setText(sTitleWithCount);
		},

		/**
		 * Checks if there is a change in variant data during edit mode
		 * @memberof startv2appli.controller.Detail
		 * @return {Boolean} - Whether the view and edit data is same for Variants or not
		 * @author I330888
		 */
		_checkIsSameDataVariants: function () {
			var aVariantsViewRows = this.oVariantsViewTable.getModel().getProperty("/").rows;
			var aVariantsEditRows = this.oVariantsEditTable.getModel().getProperty("/").rows;
			var isSameVariantData = (aVariantsViewRows.length === aVariantsEditRows.length) && aVariantsEditRows.every(function (element,
				index) {
				return JSON.stringify(element) === JSON.stringify(aVariantsViewRows[index]);
			});
			return isSameVariantData;
		},

		/**
		 * Changes the data in variant Edit model when the Switch is changed in Edit Variant Screen
		 * @memberof startv2appli.controller.Detail
		 * @param {sap.ui.base.Event} oEvent - The event that triggered this function
		 * @author I330888
		 */
		onSetExecuteVariants: function (oEvent) {
			var oSource = oEvent.getSource();
			var bSwitchState = oEvent.getParameter("state");
			var oSelectedObject = oSource.getBindingContext().getObject();
			if (oSelectedObject) {
				if (bSwitchState) {
					oSelectedObject.SEL_EXEC = "X";
				} else if (!bSwitchState) {
					oSelectedObject.SEL_EXEC = "";
				}
			}
		},

		/**
		 * Handles the selection of Variants before execution
		 * @memberof startv2appli.controller.Detail
		 * @param {sap.ui.base.Event} oEvent - The event that triggered this function
		 * @author I330888
		 */
		handleVariantsExecDetails: function (oEvent) {
			var key = oEvent.getParameter("key");
			if (key === "Variants" && this.oVariantsExecTable === undefined) {
				this.oVariantsExecTable = sap.ui.core.Fragment.byId("executeWithParameter", "variantsViewTable");
				var aVariantsExecData = this.oVariantsViewTable.getModel().getProperty("/").rows;
				this._bindVariantsViewTable(this.oVariantsExecTable, aVariantsExecData);
				var aVariantsItems = this.oVariantsExecTable.getItems();
				for (var i = 0; i < aVariantsItems.length; i++) {
					aVariantsItems[i].getCells()[0].setProperty("enabled", true);
					aVariantsItems[i].getCells()[0].attachChange(this.onSetExecuteVariants);
				}
			}
		},

		openLATSettings: function (oEvent) {
            this.getLATDetails();
			this.getSelectedLanguagesForTestCase();
			if (!this.oLanguageParametersDialog) {
				this.oLanguageParametersDialog = sap.ui.xmlfragment(
					"startv2appli.fragment.LATDetails",
					this
				);
				this.oLanguageParametersDialog.setModel(this.oTestcaseDetailsModel, "testcaseDetails");
				this.getView().addDependent(this.oLanguageParametersDialog);
			}
			if (!this.oLanguageParametersDialog.isOpen()) {
				this.oLanguageParametersDialog.open();
			}
		},
		
		onSaveLanguageParameters: function (oEvent) {
			//this.clearModel(this.oTestcaseDetailsModel, "copyToName");
			//	this.clearModel(this.oTestcaseDetailsModel, "testCopyDescription");
			//	this.clearModel(this.oTestcaseDetailsModel, "softwareComponentCopy");
			//	this.clearModel(this.oTestcaseDetailsModel, "releaseCopy");
			//	this.oTestcaseDetailsModel.setProperty("/sPackageCopy", "$TMP");
			//	this.oTestcaseDetailsModel.setProperty("/testcaseVersionCopy", this.oTestcaseDetailsModel.getProperty("/testcaseVersion"));

			//console.log(that.oViewModel.getProperty("/mode"));
			if (this.oViewModel.getProperty("/mode") === "edit") {
				that.oTestcaseDetailsModel.setProperty("/selectedLanguages", sap.ui.getCore().byId("latLanguagesCombo").getSelectedKeys());
				this.saveLanguageDetails();
			}
			this.oLanguageParametersDialog.close();
			this.oLanguageParametersDialog.destroy();
			this.oLanguageParametersDialog = null;
		},
		onCancelLanguageParameters: function (oEvent) {
			this.oLanguageParametersDialog.close();
			this.oLanguageParametersDialog.destroy();
			this.oLanguageParametersDialog = null;
		},
		saveLanguageDetails: function (oEvent) {
			var applicationComponent = that.oTestcaseDetailsModel.getProperty("/appComponent");
			var translationSys = that.oTestcaseDetailsModel.getProperty("/translationSys");
			var appName = that.oTestcaseDetailsModel.getProperty("/appName");
			var gtpTestPlan = that.oTestcaseDetailsModel.getProperty("/gtpTestPlan");
			var testSystem = that.oTestcaseDetailsModel.getProperty("/testSys");

			var oLanguageSettingsData = {
				"TestcaseId": this.oTestcaseData.TestcaseId,
				"TranslationSys": translationSys,
				"AppComponent": applicationComponent,
				"AppName": appName,
				"GtpTestPaln": gtpTestPlan,
				"TestSys": testSystem
			};
			var latSettingsURL = '/LATSettingsSet';
			this.getOwnerComponent().getModel().create(latSettingsURL, oLanguageSettingsData, {
				async: true,

				success: function (oData, oResponse) {
					sap.m.MessageToast.show("Language Settings Updated successfully");
					var selectedLanguages = that.oTestcaseDetailsModel.getProperty("/selectedLanguages");
					if (applicationComponent !== "" && translationSys !== "" && appName !== "" && testSystem !== "") {
						that.oTestcaseDetailsModel.setProperty("/validLanguageDetails", true);
						that.getView().byId("latDetailsBtn").setType(sap.m.ButtonType.Accept);
					}

					/*	if (selectedLanguages.length === 0) {
							selectedLanguages = ["1Q", "2Q", "DE", "FR"];
						}*/
					if (selectedLanguages.length > 0) {
						that.createLATVariants(selectedLanguages);
					} else {
						that.createLATVariants([]);
					}

					//var jsonModel = new sap.ui.model.json.JSONModel(oResponse.data);

				},
				error: function (oError) {

					that.showErrorMessage("Could not update LAT settings");

				}
			});
		},

		/**
		 * Called when the maintain user log category button is clicked in edit mode
		 * @memberof startv2appli.controller.Detail
		 * @param {sap.ui.base.Event} oEvent - The event that triggered this function
		 * @author I330888
		 */
		onMaintainLogCategoryBtn: function (oEvent) {
			if (!this.oLogCategoryDialog) {
				this.oLogCategoryDialog = sap.ui.xmlfragment(this.getView().getId(), "startv2appli.fragment.MaintainLogCategory", this);
			}
			this.getView().addDependent(this.oLogCategoryDialog);

			var sUserLogUrl = "/UpdateUserLogCatSet";
			var testCaseFilter = new sap.ui.model.Filter("TestcaseName", sap.ui.model.FilterOperator.EQ, this.sTestcaseName);
			var testCaseVersionFilter = new sap.ui.model.Filter("Version", sap.ui.model.FilterOperator.EQ, this.sTestcaseVersion);
			var aFilters = [];
			aFilters.push(testCaseFilter);
			aFilters.push(testCaseVersionFilter);

			if (this.oView) {
				this.oView.setBusyIndicatorDelay(0);
				this.oView.setBusy(true);
			}

			var that = this;
			this.getOwnerComponent().getModel().read(sUserLogUrl, {
				filters: aFilters,
				async: true,
				success: function (oData, oResponse) {
					that.oView.setBusy(false);
					var oModel = new sap.ui.model.json.JSONModel(oData);
					that.oLogCategoryDialog.setModel(oModel, "logCategoryModel");
					var oModelEditData = jQuery.extend(true, {}, oData);
					var oModelEdit = new sap.ui.model.json.JSONModel(oModelEditData);
					that.oLogCategoryDialog.setModel(oModelEdit, "logCategoryModelView");
					if (!that.oLogCategoryDialog.isOpen()) {
						that.oLogCategoryDialog.open();
					}
				},
				error: function (oError) {
					that.oView.setBusy(false);
				}
			});

		},
		validateLATFields: function (oEvent) {
			var newValue = oEvent.getParameter("newValue");
			//this.setValueState(sap.ui.core.ValueState.Success); //you can also use None, or just remove this line
			if (newValue.trim() === "") {
				oEvent.getSource().setValueState(sap.ui.core.ValueState.Error);
				oEvent.getSource().setValueStateText("Field cannot be empty");
			} else {
				oEvent.getSource().setValueState(sap.ui.core.ValueState.None);
				//oEvent.getSource().setValueStateText("Field cannot be empty");
			}
		},

		/**
		 * Called when save is clicked in maintain user log category
		 * @memberof startv2appli.controller.Detail
		 * @param {sap.ui.base.Event} oEvent - The event that triggered this function
		 * @author I330888
		 */
		onSaveLogCategory: function (oEvent) {
			this.oLogCategoryDialog.setBusy(true);
			var oLogCategoryModel = this.oLogCategoryDialog.getModel("logCategoryModel");
			var oOldLogsModel = this.oLogCategoryDialog.getModel("logCategoryModelView");
			var oOldLogsTableModel = this.oView.byId("logHistoryTable").getModel("OldLogsModel");
			var oLogCategoryData = oLogCategoryModel.getData();
			var oLogCategoryOldData = oOldLogsModel.getData();
			var oOldLogsTableData = oOldLogsTableModel.getData();
			var aUpdateLogCat = [];
			var aPromises = [];
			var sServiceUrl = "";

			for (var i = 0; i < oLogCategoryData.results.length; i++) {
				if (oLogCategoryData.results[i].UserDefLogCat !== oLogCategoryOldData.results[i].UserDefLogCat || oLogCategoryData.results[i].UserDefReason !==
					oLogCategoryOldData.results[i].UserDefReason) {
					var oUpdateLogCatData = {};
					oUpdateLogCatData.LogNum = oLogCategoryData.results[i].LogNum;
					oUpdateLogCatData.UserDefLogCat = oLogCategoryData.results[i].UserDefLogCat;
					oUpdateLogCatData.UserDefReason = oLogCategoryData.results[i].UserDefReason;
					sServiceUrl = "/" + this.getModel().createKey("UpdateUserLogCatSet", {
						LogNum: oUpdateLogCatData.LogNum
					});
					aPromises.push(this.ODataHelper.callOData(this.getOwnerComponent().getModel(), sServiceUrl, "PUT", {}, oUpdateLogCatData));
					aUpdateLogCat.push(oUpdateLogCatData);
				}
			}

			if (aUpdateLogCat.length === 0) {
				this.oLogCategoryDialog.setBusy(false);
				this.oLogCategoryDialog.close();
				this.clearModel(oLogCategoryModel);
				sap.m.MessageToast.show(that.resourceBundle.getText("XTXT_NO_CHANGE_USER_LOGCAT"));
				return;
			}

			Promise.all(aPromises).then(function (oData) {
				// When everything is successful, set the Busy property of the page to true and show a success message
				that.oLogCategoryDialog.setBusy(false);
				sap.m.MessageToast.show(that.resourceBundle.getText("XTXT_SAVE_USER_LOGCAT"));
				// for(var i=0; i < aUpdateLogCat.length; i++){
				// 	for (var j = 0; j < oOldLogsTableData.results.length; j++) {
				// 		if(oOldLogsTableData.results[j].Lognr === aUpdateLogCat[i].LogNum){
				// 			oOldLogsTableData.results[j].UserdefLogcat = aUpdateLogCat[i].UserDefLogCat;
				// 		}
				// 	}	
				// }

				that.oLogCategoryDialog.close();
				that.clearModel(oLogCategoryModel);
			}).catch(function (oError) {
				that.oLogCategoryDialog.setBusy(false);
				var sResponseMessage = that.Utils.getErrorMessage(oError);
				MessageBox.error(sResponseMessage);
			});
		},

		/**
		 * Called when close is clicked in maintain user log category
		 * @memberof startv2appli.controller.Detail
		 * @param {sap.ui.base.Event} oEvent - The event that triggered this function
		 * @author I330888
		 */
		onCloseLogCategory: function (oEvent) {
			this.oLogCategoryDialog.close();
			this.clearModel(this.oLogCategoryDialog.getModel("logCategoryModel"));
		},

		onDebugModeSwitchStateChange: function (oEvent) {
			var state = oEvent.getSource().getState();
			this.oTestcaseDetailsModel.setProperty("/isDebugMode", state);
			if (state === true) {
				that.oTestcaseDetailsModel.setProperty("/isDebugValid", false);
			} else {
				that.oTestcaseDetailsModel.setProperty("/isDebugValid", true);
			}
			this.oTestcaseDetailsModel.setProperty("/debugSteps", "");
		},

		checkDebugSteps: SimpleType.extend("debugSteps", {
			formatValue: function (sValue) {
				return sValue;
			},
			parseValue: function (sValue) {
				return sValue;
			},
			validateValue: function (sValue) {
				var oStepData = {};
				try {
					oStepData = that.XMLUtils.parseTCXML(decodeURIComponent(atob(that.oTestcaseDetailsModel.getProperty("/variantXml"))));
				} catch (ex) {
					oStepData = that.XMLUtils.parseTCXML(atob(that.oTestcaseDetailsModel.getProperty("/variantXml")));
				}
				var incorrectDebugStepsSyntax = "Incorrect syntax of steps";
				if (sValue.match(/^(\d+(,\d+)*)?$/)) {
					var splitValue = sValue.split(",");
					for (var i = 0; i < splitValue.length; i++) {
						if (splitValue[i] > oStepData.testStepsModel.length || splitValue[i] < 1) {
							that.oTestcaseDetailsModel.setProperty("/isDebugValid", false);
							throw new ValidateException(incorrectDebugStepsSyntax + ": Step " + splitValue[i] + " does not exist");
						}
					}
					that.oTestcaseDetailsModel.setProperty("/isDebugValid", true);
				} else if (sValue !== "ALL") {
					that.oTestcaseDetailsModel.setProperty("/isDebugValid", false);
					throw new ValidateException(incorrectDebugStepsSyntax);
				} else {
					that.oTestcaseDetailsModel.setProperty("/isDebugValid", true);
				}
			}
		}),

		/**
		 * Called when the button for View Check/Export is pressed
		 * @memberof startv2appli.controller.Detail
		 * @param {sap.ui.base.Event} oEvent - The event that triggered this function
		 * @author I330888
		 */
		onCheckExportStepsPress: function (oEvent) {
			if (!this.oCheckExportStepsDialog) {
				this.oCheckExportStepsDialog = sap.ui.xmlfragment(this.getView().getId(),
					"startv2appli.fragment.CheckExportSteps",
					this
				);
				this.getView().addDependent(this.oCheckExportStepsDialog);
			}

			var sCheckSteps = "";
			var sExportSteps = "";
			var aSteps = this.oViewTable.getModel("activityListModel").getData().activity;
			for (var i = 0; i < aSteps.length; i++) {
				if (aSteps[i].check !== "" || aSteps[i].checkParameter !== "" || aSteps[i].formulaName.includes("$CHECK")) {
					if (sCheckSteps === "") {
						sCheckSteps = aSteps[i].Step_No;
					} else {
						sCheckSteps = sCheckSteps + ", " + aSteps[i].Step_No;
					}

				} else if (aSteps[i].exportParameter !== "") {
					if (sExportSteps === "") {
						sExportSteps = aSteps[i].Step_No;
					} else {
						sExportSteps = sExportSteps + ", " + aSteps[i].Step_No;
					}
				}
			}

			if (sCheckSteps === "") {
				sCheckSteps = "No Steps";
			}

			if (sExportSteps === "") {
				sExportSteps = "No Steps";
			}

			var oCheckExportStepsModel = new JSONModel({
				checkSteps: sCheckSteps,
				exportSteps: sExportSteps
			});
			this.oCheckExportStepsDialog.setModel(oCheckExportStepsModel, "checkExportSteps");

			if (!this.oCheckExportStepsDialog.isOpen()) {
				this.oCheckExportStepsDialog.open();
			}
		},
		InstallLinkPress: function () {
			window.open("https://wiki.wdf.sap.corp/wiki/display/STARTtool/START+Installation");
		},

		/**
		 * Called when OK is pressed in the Check/Export Steps fragement
		 * @memberof startv2appli.controller.Detail
		 * @param {sap.ui.base.Event} oEvent - The event that triggered this function
		 * @author I330888
		 */
		closeCheckExportSteps: function (oEvent) {
			this.oCheckExportStepsDialog.close();
			this.clearModel(this.oCheckExportStepsDialog.getModel("checkExportSteps"));
		},
		
		onSTARTAssistant: function(oEvent){
			STARTAssistant.startListener();
		}
	});
});