sap.ui.define([
	"jquery.sap.global",
	"sap/ui/core/mvc/Controller",
	"sap/ui/core/routing/History",
	"sap/ui/model/json/JSONModel",
	"startv2appli/model/formatter",
	"startv2appli/model/tableFormatter",
	"startv2appli/model/customCodeFormatter",
	"startv2appli/util/XMLUtils",
	"startv2appli/util/ODataHelper",
	"startv2appli/util/Utils",
	"sap/m/MessageBox"
], function(jQuery, Controller, History, JSONModel, formatter, tableFormatter, customCodeFormatter, XMLUtils, ODataHelper, Utils,
	MessageBox) {
	"use strict";
	var oTargetField;
	var oSDCField;
	var oUsernameField;
	var oSystemField;
	var oClientField;
	return Controller.extend("startv2appli.controller.BaseController", {

		/**
		 * Global Variables used in all controllers
		 * Defining the formatters here allows the use in all controllers that extends the base controller
		 * Also defined the models here so that all controllers would be able to access them
		 * 
		 */
		formatter: formatter,
		tableFormatter: tableFormatter,
		customCodeFormatter: customCodeFormatter,
		XMLUtils: XMLUtils,
		ODataHelper: ODataHelper,
		Utils: Utils,
		bUserTestcases: false,
		oViewModel: undefined,
		oMasterList: undefined,
		oMasterPage: undefined,
		oDetailPage: undefined,
		oViewTable: undefined,
		oEditTable: undefined,
		oEventBus: undefined,
		oTestcaseListModel: undefined,
		sUrlTargetSystem: undefined,
		/**
		 * Convenience method for accessing the router in every controller of the application.
		 * @public
		 * @returns {sap.ui.core.routing.Router} the router for this component
		 */
		getRouter: function() {
			return this.getOwnerComponent().getRouter();
		},

		/**
		 * Convenience method for getting the view model by name in every controller of the application.
		 * @public
		 * @param {string} sName the model name
		 * @returns {sap.ui.model.Model} the model instance
		 */
		getModel: function(sName) {
			return this.getOwnerComponent().getModel(sName);
		},

		/**
		 * Convenience method for setting the view model in every controller of the application.
		 * @public
		 * @param {sap.ui.model.Model} oModel the model instance
		 * @param {string} sName the model name
		 * @returns {sap.ui.mvc.View} the view instance
		 */
		setModel: function(oModel, sName) {
			return this.getView().setModel(oModel, sName);
		},

		/**
		 * Convenience method for getting the resource bundle.
		 * @public
		 * @returns {sap.ui.model.resource.ResourceModel} the resourceModel of the component
		 */
		getResourceBundle: function() {
			return this.getOwnerComponent().getModel("i18n").getResourceBundle();
		},

		getCreationMode: function() {
			return this.creationMode;
		},

		setCreationMode: function(mode) {
			this.creationMode = mode;
		},

		/**
		 * Event handler for navigating back.
		 * It there is a history entry or an previous app-to-app navigation we go one step back in the browser history
		 * If not, it will replace the current entry of the browser history with the master route.
		 * @public
		 */
		onNavBack: function() {
			var sPreviousHash = History.getInstance().getPreviousHash(),
				oCrossAppNavigator = sap.ushell.Container.getService("CrossApplicationNavigation");

			if (sPreviousHash !== undefined || !oCrossAppNavigator.isInitialNavigation()) {
				history.go(-1);
			} else {
				this.getRouter().navTo("master", {}, true);
			}
		},
		getEventBus: function() {
			return sap.ui.getCore().getEventBus();
		},
		getViewModel: function() {
			return new JSONModel({
				busy: false,
				delay: 0,
				mode: "view",
				oldRec: "false",
				extendedMode: false,
				NonStart: false,
				groupName: "",
				nonStartTech: "Python"
			});
		},

		clearData: function() {
			var sContext = "";
			var oModel, oSource;
			if (oSDCField) {
				sContext = oSDCField.data("context");
				oSource = oSDCField;
			} else if (oSystemField) {
				sContext = oSystemField.data("context");
				oSource = oSystemField;
			}
			if (sContext) {
				switch (sContext) {
					case "additionalDetails":
						oModel = oSource.getModel("oAdditionalDetailsModel");
						// handleSdcClose() clears the properties for additional details.
						// Hence no extra code required at this time
						break;
					case "execution":
						oModel = oSource.getModel("testcaseDetails");
						oModel.setProperty("/execURL", "");
						oModel.setProperty("/execUsername", "");
						break;
					case "creation":
						oModel = oSource.getModel("tcCreateModel");
						oModel.setProperty("/system", "");
						oModel.setProperty("/client", "");
						oModel.setProperty("/sdc", "");
						oModel.setProperty("/username", "");
						oModel.setProperty("/rfc", "");
						oModel.setProperty("/url", "");
						oModel.setProperty("/username", "");
						break;
					default:
						break;
				}
			} else {
				if (oSDCField)
					oSDCField.setValue(""); // Create test case/Execute/Additional Details
				if (oTargetField)
					oTargetField.setValue(""); // Create test case/Execute/Additional Details
				if (oClientField)
					oClientField.setValue(""); // Create test case
				if (oSystemField)
					oSystemField.setValue(""); // Create test case
				if (sap.ui.getCore().byId("url"))
					sap.ui.getCore().byId("url").setValue(""); // Create Test case
				if (oUsernameField)
					oUsernameField.setValue(""); // Create test case
				if (sap.ui.getCore().byId("execURL"))
					sap.ui.getCore().byId("execURL").setValue(""); // Execution
				if (sap.ui.getCore().byId("execUsername"))
					sap.ui.getCore().byId("execUsername").setText(""); // Execution
				if (sap.ui.getCore().byId("uname"))
					sap.ui.getCore().byId("uname").setValue(""); // Create Test case
			}
			if (sap.ui.getCore().byId("autologin"))
				sap.ui.getCore().byId("autologin").setSelected(false); // Create Test case
			if (sap.ui.getCore().byId("autologinEdit"))
				sap.ui.getCore().byId("autologinEdit").setSelected(false);

		},

		onSwitchStateChange: function(oEvent) {
			var state = oEvent.getSource().getState();
			var oTestcaseModel = sap.ui.getCore().getModel("tcCreateModel");
			oTestcaseModel.setProperty("/switchState", state);
			this.clearData();
		},

		onAutoLoginCheck: function(oEvent) {
			var state = oEvent.getSource().getSelected();
			var oTestcaseModel = sap.ui.getCore().getModel("tcCreateModel");
			if (state) {
				oTestcaseModel.setProperty("/autoLogin", "X");
			} else {
				oTestcaseModel.setProperty("/autoLogin", "");
			}
		},

		onSystemHelp: function(oEvent) {
			var that = this;
			oSystemField = oEvent.getSource();
			if (!this.systemHelpDialog) {
				this.systemHelpDialog = sap.ui.xmlfragment(
					"startv2appli.fragment.SystemValueHelp",
					this
				);
			}
			this.getView().addDependent(this.systemHelpDialog);
			this.systemHelpDialog.open();
			this.systemHelpDialog.setBusy(true);
			this.ODataHelper.callOData(this.getOwnerComponent().getModel(), "/DefaultSDC_TargetSet", "GET", {}).then(function(oData) {
					var oModel = new JSONModel();
					oModel.setData(oData);
					sap.ui.getCore().byId("systemDialog").setModel(oModel, "systemModel");
					that.systemHelpDialog.setBusy(false);
				})
				.catch(function(oError) {
					that.systemHelpDialog.setBusy(false);
					jQuery.sap.log.error("Could not obtain data");
				});
		},

		handleSystemSearch: function(oEvent) {
			var sValue = oEvent.getParameter("value");
			var oFilter = new sap.ui.model.Filter("SystemName", sap.ui.model.FilterOperator.Contains, sValue);
			var oBinding = oEvent.getSource().getBinding("items");
			oBinding.filter([oFilter]);
		},

		handleSystemClose: function(oEvent) {
			var aContexts = oEvent.getParameter("selectedContexts");
			if (aContexts.length) {
				var sSelectedSystem = aContexts.map(function(oContext) {
					return oContext.getObject().SystemName;
				})[0];
				this.clearData();
				oSystemField.setValue(sSelectedSystem);
			}
			oEvent.getSource().getBinding("items").filter([]);
			this.onDialogClose();
		},

		onClientHelp: function(oEvent) {
			var that = this;
			oClientField = oEvent.getSource();
			if (!this.clientHelpDialog) {
				this.clientHelpDialog = sap.ui.xmlfragment(
					"startv2appli.fragment.ClientValueHelp",
					this
				);
				this.getView().addDependent(this.clientHelpDialog);
			}
			this.clientHelpDialog.open();
			this.clientHelpDialog.setBusy(true);
			var systemValue = oSystemField.getValue();
			var oFilter = "";
			oFilter = new sap.ui.model.Filter("SystemName", sap.ui.model.FilterOperator.EQ, systemValue);
			var clientUrl = "/DefaultSDC_TargetSet";
			this.ODataHelper.callOData(this.getOwnerComponent().getModel(), clientUrl, "GET", {
					"filters": [oFilter]
				}).then(function(oData) {
					var oModel = new JSONModel();
					oModel.setData(oData);
					sap.ui.getCore().byId("clientDialog").setModel(oModel, "clientModel");
					that.clientHelpDialog.setBusy(false);
				})
				.catch(function(oError) {
					that.clientHelpDialog.setBusy(false);
					jQuery.sap.log.error("Could not obtain data");
				});
		},

		handleClientSearch: function(oEvent) {
			var sValue = oEvent.getParameter("value");
			var oFilter = new sap.ui.model.Filter("Client", sap.ui.model.FilterOperator.Contains, sValue);
			var oBinding = oEvent.getSource().getBinding("items");
			oBinding.filter([oFilter]);
		},

		handleClientClose: function(oEvent) {
			var aContexts = oEvent.getParameter("selectedContexts");
			if (aContexts.length) {
				var sSelectedClient = aContexts.map(function(oContext) {
					return oContext.getObject().Client;
				})[0];
				if (oSDCField)
					oSDCField.setValue("");
				if (oTargetField)
					oTargetField.setValue("");
				oClientField.setValue(sSelectedClient);
				sap.ui.getCore().byId("url").setValue("");
				if (oUsernameField === undefined) {
					oUsernameField = sap.ui.getCore().byId("username");
				}
				oUsernameField.setValue("");
				// Currently this method can be called only during recording - opens up the CreateTestcase fragment
				// Hence it would be sufficient to clear the required properties in the tcCreateModel bound to the fragment
				// Bug Fix: BCP 1870140553
				var oModel = oClientField.getModel("tcCreateModel");
				if (oModel) {
					oModel.setProperty("/rfc", "");
					oModel.setProperty("/url", "");
					oModel.setProperty("/username", "");
				}
			}
			oEvent.getSource().getBinding("items").filter([]);
		},

		onSDCHelp: function(oEvent) {
			var that = this;
			var systemValue = "";
			var oTcCreateModel;
			var switchState = false;
			oSDCField = oEvent.getSource();
			if (oSystemField) {
				oTcCreateModel = oSystemField.getModel("tcCreateModel");
				systemValue = oSystemField.getValue();
			}
			if (oTcCreateModel) {
				switchState = oTcCreateModel.getProperty("/switchState");
			}
			if (oSystemField && oSystemField.getVisible() && switchState) {
				if (!this.sdcHelpDialog2) {
					this.sdcHelpDialog2 = sap.ui.xmlfragment(
						"startv2appli.fragment.SDCValueHelp2", this
					);
				}
				this.getView().addDependent(this.sdcHelpDialog2);
				this.sdcHelpDialog2.open();
				this.sdcHelpDialog2.setBusy(true);
				var clientValue = oClientField.getValue();
				if (systemValue && clientValue) {
					var oFilter1 = new sap.ui.model.Filter("SystemName", sap.ui.model.FilterOperator.EQ, systemValue);
					var oFilter2 = new sap.ui.model.Filter("Client", sap.ui.model.FilterOperator.EQ, clientValue);
					this.ODataHelper.callOData(this.getOwnerComponent().getModel(), "/DefaultSDC_TargetSet", "GET", {
							"filters": [oFilter1, oFilter2]
						}).then(function(oData) {
							var oModel = new JSONModel();
							oModel.setData(oData);
							sap.ui.getCore().byId("sdcDialog").setModel(oModel, "sdcModel");
							that.sdcHelpDialog2.setBusy(false);
						})
						.catch(function(oError) {
							that.sdcHelpDialog2.setBusy(false);
							jQuery.sap.log.error("Could not obtain data");
						});
				}
			} else {
				if (!this.sdcHelpDialog) {
					this.sdcHelpDialog = sap.ui.xmlfragment(
						"startv2appli.fragment.SdcValueHelp",
						this
					);
				}
				this.getView().addDependent(this.sdcHelpDialog);
				this.sdcHelpDialog.open();
			}
		},

		handleSdcSearch: function(oEvent) {
			var sValue = oEvent.getParameter("value");
			var systemValue = "";
			var oFilter = "";
			if (oSystemField) {
				systemValue = oSystemField.getValue();
			}
			if (systemValue === "") {
				oFilter = new sap.ui.model.Filter("Sdc", sap.ui.model.FilterOperator.Contains, sValue);
			} else {
				oFilter = new sap.ui.model.Filter("SdcName", sap.ui.model.FilterOperator.Contains, sValue);
			}
			var oBinding = oEvent.getSource().getBinding("items");
			oBinding.filter([oFilter]);
		},

		handleSdcCancel: function(oEvent) {
			var oBinding;
			if (this.sdcHelpDialog) {
				oBinding = this.sdcHelpDialog.getBinding("items");
				oBinding.filter([]);
			}
			if (this.sdcHelpDialog2) {
				oBinding = this.sdcHelpDialog2.getBinding("items");
				oBinding.filter([]);
			}
		},

		handleSdcClose: function(oEvent) {
			var sContext = "";
			var aContexts = oEvent.getParameter("selectedContexts");
			if (aContexts.length) {
				var sSelectedSdc = aContexts.map(function(oContext) {
					return undefined === oContext.getObject().SdcName ? oContext.getObject().Sdc : oContext.getObject().SdcName;
				})[0];
				if (oSDCField) {
					oSDCField.setValue(sSelectedSdc);
					sContext = oSDCField.data("context");
				}
				if (sContext === "additionalDetails") {
					oSDCField.getModel("oAdditionalDetailsModel").setProperty("/Testsys", "");
					oSDCField.getModel("oAdditionalDetailsModel").setProperty("/SoftwareCompone", "");
					oSDCField.getModel("oAdditionalDetailsModel").setProperty("/SysRelease", "");
					oSDCField.getModel("oAdditionalDetailsModel").setProperty("/UserTarget", "");
					oSDCField.getModel("oAdditionalDetailsModel").setProperty("/BaseUrl", "");
				} else if (sContext === "execution") {
					oSDCField.getModel("testcaseDetails").setProperty("/execTargetSystem", "");
					oSDCField.getModel("testcaseDetails").setProperty("/execURL", "");
					oSDCField.getModel("testcaseDetails").setProperty("/execUsername", "");
				} else if (sContext === "creation") {
					oSDCField.getModel("tcCreateModel").setProperty("/rfc", "");
					oSDCField.getModel("tcCreateModel").setProperty("/url", "");
					oSDCField.getModel("tcCreateModel").setProperty("/username", "");
				} else if (sContext === "versionmngt") {
					oSDCField.getModel("versiondatamngtModel").setProperty("/rfc", "");
					oSDCField.getModel("versiondatamngtModel").setProperty("/SoftwareComp", "");
				}
				if (oUsernameField) {
					oUsernameField.setValue("");
				}
			}
			oEvent.getSource().getBinding("items").filter([]);
			this.onDialogClose();
			oTargetField = undefined;
		},

		onUsernameHelp: function(oEvent) {
			var that = this;
			oUsernameField = oEvent.getSource();
			if (!this.usernameHelpDialog) {
				this.usernameHelpDialog = sap.ui.xmlfragment(
					"startv2appli.fragment.UsernameValueHelp",
					this
				);
				this.getView().addDependent(this.usernameHelpDialog);
			}
			this.usernameHelpDialog.open();
			this.usernameHelpDialog.setBusy(true);
			var sdcValue = oSDCField.getValue();
			var systemValue = oSystemField.getValue();
			var clientValue = oClientField.getValue();
			var oFilter1 = new sap.ui.model.Filter("SystemName", sap.ui.model.FilterOperator.EQ, systemValue);
			var oFilter2 = new sap.ui.model.Filter("Client", sap.ui.model.FilterOperator.EQ, clientValue);
			var oFilter3 = new sap.ui.model.Filter("SdcName", sap.ui.model.FilterOperator.EQ, sdcValue);
			var oUserNameSorter = new sap.ui.model.Sorter("Username");
			this.ODataHelper.callOData(this.getOwnerComponent().getModel(), "/DefaultSDC_TargetSet", "GET", {
					"filters": [oFilter1, oFilter2, oFilter3]
				}).then(function(oData) {
					var oModel = new JSONModel();
					oModel.setData(oData);
					that.usernameHelpDialog.setModel(oModel, "usernameModel");
					if (that.usernameHelpDialog.getBinding("items")) {
						that.usernameHelpDialog.getBinding("items").sort(oUserNameSorter);
					}
					that.usernameHelpDialog.setBusy(false);
				})
				.catch(function(oError) {
					that.usernameHelpDialog.setBusy(false);
					jQuery.sap.log.error("Could not obtain data");
				});
		},

		handleUsernameSearch: function(oEvent) {
			var sValue = oEvent.getParameter("value");
			var oFilter = new sap.ui.model.Filter("Username", sap.ui.model.FilterOperator.Contains, sValue);
			var oBinding = oEvent.getSource().getBinding("items");
			oBinding.filter([oFilter]);
		},

		handleUsernameClose: function(oEvent) {
			var aContexts = oEvent.getParameter("selectedContexts");
			if (aContexts.length) {
				var sSelectedUsername = aContexts.map(function(oContext) {
					return oContext.getObject().Username;
				})[0];
				var sSelectedTargetSystem = aContexts.map(function(oContext) {
					return oContext.getObject().Testsystem;
				})[0];
				var sSelectedHostName = aContexts.map(function(oContext) {
					return oContext.getObject().Hostname;
				})[0];
				var sSelectedPathPrefix = aContexts.map(function(oContext) {
					return oContext.getObject().PathPrefix;
				})[0];
				var url = "https://" + sSelectedHostName + sSelectedPathPrefix;
				oUsernameField.setValue(sSelectedUsername);
				oUsernameField.getModel("tcCreateModel").setProperty("/rfc", sSelectedTargetSystem);
				oUsernameField.getModel("tcCreateModel").setProperty("/url", url);
				this.onDialogClose();
			}
		},

		onTGTSYSHelp: function(oEvent) {
			var that = this;
			var oSource = oEvent.getSource();
			var sContext = oSource.data("context");
			var sdcValue = "";
			oTargetField = oSource;
			if (!this.targetsysHelpDialog) {
				this.targetsysHelpDialog = sap.ui.xmlfragment(
					"startv2appli.fragment.TargetsysValueHelp",
					this
				);
				this.getView().addDependent(this.targetsysHelpDialog);
			}
			this.targetsysHelpDialog.open();
			this.targetsysHelpDialog.setBusy(true);
			if (sap.ui.getCore().byId("system") && sap.ui.getCore().byId("system").getVisible()) {
				sdcValue = oSDCField.getValue();
				var systemValue = oSystemField.getValue();
				var clientValue = oClientField.getValue();
				var usernameValue = oUsernameField.getValue();
				var oFilter1 = new sap.ui.model.Filter("SystemName", sap.ui.model.FilterOperator.EQ, systemValue);
				var oFilter2 = new sap.ui.model.Filter("Client", sap.ui.model.FilterOperator.EQ, clientValue);
				var oFilter3 = new sap.ui.model.Filter("SdcName", sap.ui.model.FilterOperator.EQ, sdcValue);
				var oFilter4 = new sap.ui.model.Filter("Username", sap.ui.model.FilterOperator.EQ, usernameValue);
				var filters = [oFilter1, oFilter2, oFilter3, oFilter4];
				/*				if(this.getCreationMode() === "create_version"){
									var ofilter5 = 	new sap.ui.model.Filter("RfcType", sap.ui.model.FilterOperator.EQ, "3");
									filters.push(ofilter5);
								}*/
				var oUserNameSorter = new sap.ui.model.Sorter("Username");
				this.ODataHelper.callOData(this.getOwnerComponent().getModel(), "/DefaultSDC_TargetSet", "GET", {
						"filters": filters
					}).then(function(oData) {
						var oModel = new JSONModel();
						oModel.setData(oData);
						
						//setting the Http Destination using Hostname and Path Prefix in model
						var dataLength = oData.results.length;
						for(var i = 0; i < dataLength; i++){
							oModel.getData().results[i].HttpDest = oData.results[i].Hostname + oData.results[i].PathPrefix;
						}
						
						that.targetsysHelpDialog.setModel(oModel, "tgtModel");
						if (that.targetsysHelpDialog.getBinding("items")) {
							that.targetsysHelpDialog.getBinding("items").sort(oUserNameSorter);
						}
						that.targetsysHelpDialog.setBusy(false);
					})
					.catch(function(oError) {
						that.targetsysHelpDialog.setBusy(false);
						jQuery.sap.log.error("Could not obtain data");
					});

			} else {
				jQuery.sap.log.info(sContext); // additionalDetails, execution, creation
				sdcValue = "";
				if (sContext === "additionalDetails") {
					sdcValue = oSource.getModel("oAdditionalDetailsModel").getProperty("/Sdc");
				} else if (sContext === "execution") {
					sdcValue = oSource.getModel("testcaseDetails").getProperty("/execSystemData");
				} else if (sContext === "creation") {
					sdcValue = oSource.getModel("tcCreateModel").getProperty("/sdc");
				} else if (sContext === "versionmngt") {
					sdcValue = oSource.getModel("versiondatamngtModel").getProperty("/sdc");
				}

				var oFilter1 = new sap.ui.model.Filter("Sdc", sap.ui.model.FilterOperator.EQ, sdcValue);
				var filters = [oFilter1];
				if (this.getCreationMode() === "create_version") {
					this.targetsysHelpDialog.setNoDataText("No type 3 RFC available to create version");
					var ofilter2 = new sap.ui.model.Filter("RfcType", sap.ui.model.FilterOperator.EQ, "3");
					filters.push(ofilter2);
				}
				var oSorter = new sap.ui.model.Sorter("Testsystem");
				var tgtSysUrl = "/TargetSystemSet";
				this.ODataHelper.callOData(this.getOwnerComponent().getModel(), tgtSysUrl, "GET", {
						"filters": filters
					}).then(function(oData) {
						var oModel = new JSONModel();
						oModel.setData(oData);
						that.targetsysHelpDialog.setModel(oModel, "tgtModel");
						if (that.targetsysHelpDialog.getBinding("items")) {
							that.targetsysHelpDialog.getBinding("items").sort(oSorter);
						}
						that.targetsysHelpDialog.setBusy(false);
					})
					.catch(function(oError) {
						that.targetsysHelpDialog.setBusy(false);
						jQuery.sap.log.error("Could not obtain data");
					});
			}
		},

		handleTargetsysSearch: function(oEvent) {
			var sValue = oEvent.getParameter("value");
			var oFilter = new sap.ui.model.Filter("Testsystem", sap.ui.model.FilterOperator.Contains, sValue);
			var oBinding = oEvent.getSource().getBinding("items");
			oBinding.filter([oFilter]);
		},

		handleTargetsysClose: function(oEvent) {

			var that = this;
			var sContext = "";
			if (oTargetField) {
				sContext = oTargetField.data("context");
			}
			var aContexts = oEvent.getParameter("selectedContexts");
			if (aContexts.length) {
				var sSelectedTargetSystem = aContexts.map(function(oContext) {
					return oContext.getObject().Testsystem;
				})[0];
				var sSelectedUrl = aContexts.map(function(oContext) {
					return oContext.getObject().HttpDest;
				})[0];
				this.sUrlTargetSystem = sSelectedUrl;
				var oTestcaseModel = sap.ui.getCore().getModel("tcCreateModel");
				oTestcaseModel.setProperty("/sUrlTgtSystem", sSelectedUrl);
				oTargetField.setValue(sSelectedTargetSystem);
			}
			oEvent.getSource().getBinding("items").filter([]);
			this.onDialogClose();
			var userNameUrl = "/TargetSystemSet";
			var sdcValue = "";
			if (sContext === "additionalDetails") {
				this.oTCAdditionalDetailsDialog.setBusy(true);
				sdcValue = oTargetField.getModel("oAdditionalDetailsModel").getProperty("/Sdc");
			} else if (sContext === "execution") {
				this.oExecuteDialog.setBusy(true);
				sdcValue = oTargetField.getModel("testcaseDetails").getProperty("/execSystemData");
			} else if (sContext === "creation") {
				sdcValue = oTargetField.getModel("tcCreateModel").getProperty("/sdc");
			} else if (sContext === "versionmngt") {
				sdcValue = oTargetField.getModel("versiondatamngtModel").getProperty("/sdc");
				oTargetField.getModel("versiondatamngtModel").setProperty("/SoftwareComp", "");
			}

			if (sContext) {
				var sdcFilter = new sap.ui.model.Filter("Sdc", sap.ui.model.FilterOperator.EQ, sdcValue);
				var targetSystemFilter = new sap.ui.model.Filter("Testsystem", sap.ui.model.FilterOperator.EQ, sSelectedTargetSystem);
				this.getOwnerComponent().getModel().read(userNameUrl, {
					filters: [sdcFilter, targetSystemFilter],
					async: true,
					success: function(oData, oResponse1) {
						var oModel = new sap.ui.model.json.JSONModel();
						oModel.setData(oData);
						var result = oModel.getProperty("/results");
						var uname, httpDest, client, language;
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
						if (uname === "") {
							MessageBox.error("Credentials not maintained in secure store");
							oTargetField.setValue("");
							if (sContext === "execution") {
								that.oExecuteDialog.setBusy(false);
								oTargetField.getModel("testcaseDetails").setProperty("/execURL", "");
								oTargetField.getModel("testcaseDetails").setProperty("/execUsername", "");
							} else if (sContext === "additionalDetails") {
								that.oTCAdditionalDetailsDialog.setBusy(false);
								oTargetField.getModel("oAdditionalDetailsModel").setProperty("/BaseUrl", "");
							} else if (sContext === "creation") {
								oTargetField.getModel("tcCreateModel").setProperty("/url", "");
								oTargetField.getModel("tcCreateModel").setProperty("/username", "");
							}
							return;
						}
						//For New Test case
						if (sContext === "creation") {
							urlVal = "";
							if (httpDest) {
								urlVal = "https://" + httpDest;
							}
							oTargetField.getModel("tcCreateModel").setProperty("/url", urlVal);
							oTargetField.getModel("tcCreateModel").setProperty("/username", uname);
						}
						//For Execution or additional details
						else if (sContext === "execution" || sContext === "additionalDetails") {
							urlVal = "";
							var oTestDetails = that.getView().getModel("testcaseDetailsModel");
							if (!oTestDetails) {
								MessageBox.error("Testcase details unknown. Please reload and try again!");
								return;
							}
							var sVariantXml = oTestDetails.getProperty("/variantXml");
							var stepData;
							if (sVariantXml) {
								try {
									stepData = that.XMLUtils.parseTCXML(decodeURIComponent(atob(sVariantXml)));
								} catch (e) {
									stepData = that.XMLUtils.parseTCXML(atob(sVariantXml));
								}
							} else {
								MessageBox.error("Invalid test case!");
								return;
							}
							var xmlURL = stepData.testData.completeUrl;
							var urlPara = "";
							if (xmlURL && xmlURL !== "") {
								urlVal = xmlURL;
								urlPara = xmlURL.split("#")[1];
							}
							if (httpDest) {
								urlVal = "https://" + httpDest;
								//Adding URL Parameters
								var aUrlParams = stepData.testData.finalParameter;
								var sUrlParams = "";
								var sParamName;
								var sParamValue;
								var sapLang = "";
								var sapClient = "";
								//checking from the server
								if (client) {
									sapClient = "sap-client=" + client;

								}
								if (language) {
									sapLang = "sap-language=" + language;
								}
                                //checking from the xml
								jQuery.each(aUrlParams, function(iIndex, oParameter) {
									sParamName = oParameter.TestplanName === undefined ? "" : oParameter.TestplanName;
									sParamValue = oParameter.urlvalue === undefined ? "" : oParameter.urlvalue;
									if (sParamName === "TESTINGMODE" && sParamValue === "") {
										// Do not add empty TESTINGMODE params
										return true;
									}

									if (sUrlParams === "") {
										sUrlParams = sUrlParams.concat(sParamName).concat("=").concat(sParamValue);
									} else {
										sUrlParams = sUrlParams + "&" + sParamName + "=" + sParamValue;
									}
								});
								
								//Giving preference to xml(user) entered values
								if (sUrlParams.toLowerCase().indexOf("sap-client") !== -1 && sUrlParams.toLowerCase().indexOf("sap-language") !== -1) {
									sUrlParams = sUrlParams;
								} else if (sUrlParams.toLowerCase().indexOf("sap-client") !== -1 && sapLang !== "") {
									sUrlParams = sUrlParams + "&" + sapLang;

								} else if (sUrlParams.toLowerCase().indexOf("sap-language") !== -1 && sapClient !== "") {
									sUrlParams = sUrlParams + "&" + sapClient;

								} else if (!(sUrlParams.toLowerCase().indexOf("sap-client") !== -1 && sUrlParams.toLowerCase().indexOf("sap-language") !== -1)) {
									if (sUrlParams !== "") {
										if (sapClient !== "") {
											sUrlParams = sUrlParams + "&" + sapClient;
										}
										if (sapLang !== "") {
											sUrlParams = sUrlParams + "&" + sapLang;
										}
									} else {
										if (sapClient !== "") {
											sUrlParams = sapClient;
											if (sapLang !== "") {
												sUrlParams = sUrlParams + "&" + sapLang;
											}
										} else if (sapLang !== "") {
											sUrlParams = sapLang;
										}
									}
								}
								//adding url parameters to the url
								if (sUrlParams.length > 0) {
									urlVal = urlVal + "?" + sUrlParams;
								}

								if (urlPara) {
									urlVal = urlVal + "#" + urlPara;
								}

								/*//Adding URL Parameters
								var aUrlParams = stepData.testData.finalParameter;
								var sUrlParams = "";
								if (aUrlParams.length > 0) {
									jQuery.each(aUrlParams, function(iIndex, oParameter) {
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
								}*/
							}
							if (sContext === "execution") {
								oTargetField.getModel("testcaseDetails").setProperty("/execURL", urlVal);
								oTestDetails.setProperty("/execURL", urlVal);
								oTargetField.getModel("testcaseDetails").setProperty("/execUsername", uname);
								that.oExecuteDialog.setBusy(false);
							} else if (sContext === "additionalDetails") {
								if (that.oTCAdditionalDetailsDialog) {
									that.oTCAdditionalDetailsDialog.setBusy(false);
								}
								oTargetField.getModel("oAdditionalDetailsModel").setProperty("/BaseUrl", urlVal);
							}
						}
					},
					error: function(oError) {
						MessageBox.error(that.Utils.getErrorMessage(oError));
						oTargetField.setValue("");
						if (sContext === "execution") {
							that.oExecuteDialog.setBusy(false);
							oTargetField.getModel("testcaseDetails").setProperty("/execURL", "");
							oTargetField.getModel("testcaseDetails").setProperty("/execUsername", "");
						} else if (sContext === "additionalDetails") {
							that.oTCAdditionalDetailsDialog.setBusy(false);
							oTargetField.getModel("oAdditionalDetailsModel").setProperty("/BaseUrl", "");
						} else if (sContext === "creation") {
							oTargetField.getModel("tcCreateModel").setProperty("/url", "");
							oTargetField.getModel("tcCreateModel").setProperty("/username", "");
						}
					}
				});
			} else {
				if (this.oExecuteDialog) {
					this.oExecuteDialog.setBusy(false);
				}
			}
		},

		onDialogClose: function(oEvent) {
			if (this.targetsysHelpDialog) {
				this.targetsysHelpDialog.destroy();
				this.targetsysHelpDialog = null;
			}
			if (this.sdcHelpDialog) {
				this.sdcHelpDialog.destroy();
				this.sdcHelpDialog = null;
			}
			if (this.sdcHelpDialog2) {
				this.sdcHelpDialog2.destroy();
				this.sdcHelpDialog2 = null;
			}
			if (this.clientHelpDialog) {
				this.clientHelpDialog.destroy();
				this.clientHelpDialog = null;
			}
			if (this.usernameHelpDialog) {
				this.usernameHelpDialog.destroy();
				this.usernameHelpDialog = null;
			}
			if (this.systemHelpDialog) {
				this.systemHelpDialog.destroy();
				this.systemHelpDialog = null;
			}
		},

		onSetOptional: function(oEvent) {
			var oSource = oEvent.getSource();
			var bSwitchState = oEvent.getParameter("state");
			var oBindingContext = oSource.getBindingContext("activityListModelEdit");
			var oSelectedObject = oBindingContext.getObject();
			if (oSelectedObject) {
				if (bSwitchState) {
					oSelectedObject.optionalStep = "X";
				} else if (!bSwitchState) {
					oSelectedObject.optionalStep = "";
				}
			}
		},

		clearModel: function(oModel) {
			this.onDialogClose();
			try {
				if (!oModel) {
					jQuery.sap.log.error("Undefined model");
					return null;
				}
				var oData = oModel.getData();
				if (arguments.length === 1) {
					// Clear the entire model
					var sValue = "";
					for (var key in oData) {
						if (oData.hasOwnProperty(key)) {
							if (key === "switchState") {
								oData[key] = false;
							} else if (key === "isHeadlessMode" || key === "isLATExecutionMode" || key === "isLATSettingsEnabled" || key ===
								"validLanguageDetails") {
								oData[key] = false;
							} else if (key === "sPackage" || key === "sPackageCopy") {
								oData[key] = "$TMP";
							} else if ((key === "editable") || (key === "required")) {
								oData[key] = true;
							} else {
								oData[key] = sValue;
								sValue = "";
							}
						}
					}
				} else if (arguments.length > 1) {
					// Clear only the keys which are passed 
					jQuery.each(Object.values(arguments).slice(1, arguments.length), function(iIndex, oKey) {
						if (oData.hasOwnProperty(oKey)) {
							if ((oKey === "editable") || (oKey === "required")) {
								oData[oKey] = true;
							}
							oData[oKey] = "";
						}
					});
				}
				oModel.refresh(true);
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
			return oModel;
		},

		AddParameters: function() {
			this.change = true;
			var oTable = sap.ui.getCore().byId("activityListEditTable1");
			// this.urlitems = Object.values(oTable.getModel("urlParam").getData().Info);
			// Object.values is not supported in IE
			this.urlitems = Object.keys(oTable.getModel("urlParam").getData().Info).map(function(e) {
				return oTable.getModel("urlParam").getData().Info[e];
			});

			oTable.getModel("urlParam").getData().Info[this.urlitems.length] = {
				"TestplanName": "",
				"urlvalue": ""
			};
			oTable.getBinding("items").refresh(true);
		},

		DeleteStepInUrlParam: function() {
			this.change = true;
			var oActivityListEditTable = sap.ui.getCore().byId("activityListEditTable1");
			var selectedRows = oActivityListEditTable.getSelectedContexts();
			if (selectedRows.length === 0) {
				MessageBox.error("No URL Parameters selected");
				return;
			}
			// var itemArray = Object.values(oActivityListEditTable.getModel("urlParam").getData().Info);
			// Object.values is not supported in IE
			var itemArray = Object.keys(oActivityListEditTable.getModel("urlParam").getData().Info).map(function(e) {
				return oActivityListEditTable.getModel("urlParam").getData().Info[e];
			});
			for (var i = selectedRows.length - 1; i >= 0; i--) {
				var path = selectedRows[i].sPath;
				var index = path.substring(path.lastIndexOf("/") + 1);
				itemArray.splice(index, 1);
			}
			var oModel1 = new sap.ui.model.json.JSONModel();
			oModel1.setData({
				"Info": itemArray
			});
			oActivityListEditTable.setModel(oModel1, "urlParam");
			oActivityListEditTable.removeSelections();
			oActivityListEditTable.getBinding("items").refresh(true);
		},

		UrlParamHandleSave: function() {
			var oTestDetails = this.getView().getModel("testcaseDetailsModel") === undefined ? "" : this.getView().getModel(
				"testcaseDetailsModel");
			var versionModel = this.getView().getModel("versionModel");
			var versionData = null;
			if (versionModel) {
				versionData = versionModel.getData();
			}
			//	var softwareComp = versionModel.getProperty("/SoftwareComp");
			var oTable = sap.ui.getCore().byId("activityListEditTable1");
			// var Tabledata = Object.values(oTable.getModel("urlParam").getData().Info);
			// Object.values is not supported in IE
			var Tabledata = Object.keys(oTable.getModel("urlParam").getData().Info).map(function(e) {
				return oTable.getModel("urlParam").getData().Info[e];
			});
			var message = "";
			for (var i = 0; i < Tabledata.length; i++) {

				if (!Tabledata[i].TestplanName || !Tabledata[i].urlvalue || (Tabledata[i].TestplanName.trim() === "") || (Tabledata[i].urlvalue.trim() ===
						"")) {
					//no skipping of validation for TESTING MODE, it is is maintained, value has to be provided, else it needs to be removed
					/*	if(Tabledata[i].TestplanName !== "TESTINGMODE")
						{
								message = "Parameters/values cannot be empty";
						}*/

				} 
				if (/^[a-zA-Z_~]/.test(Tabledata[i].TestplanName.trim()) === false) {
					message = "URL parameter should start with an alphabet/underscore";
				}
				if (message !== "") {
					sap.m.MessageBox.error(message, {
						onClose: null,
						styleClass: "",
						initialFocus: null,
						textDirection: sap.ui.core.TextDirection.Inherit
					});
					return;
				}

			}
			if (oTestDetails === "" || versionData) {
				if (this.change) {
					sap.m.MessageToast.show("Saved successfully");
					this.change = false;
				}
				var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
				oTestCaseCreationModel.setProperty("/urlParam", Tabledata);
				this._oStepData = JSON.parse(JSON.stringify(oTable.getModel("urlParam").getData().Info));
			} else {
				oTestDetails.setProperty("/urlParam", Tabledata);
				this._stepData = JSON.parse(JSON.stringify(oTable.getModel("urlParam").getData().Info));
			}
			this.closeInfoDialog3();
		},

		handleUrlParams: function() {
			if (!this._oUrlParamDialog) {
				this._oUrlParamDialog = sap.ui.xmlfragment(
					"startv2appli.fragment.UrlParametersDialog",
					this
				);
			}
			if (!this._oUrlParamDialog.isOpen()) {
				this._oUrlParamDialog.open();
			}
			var oTable = sap.ui.getCore().byId("activityListEditTable1");
			var oModel1 = new sap.ui.model.json.JSONModel();
			var oCopy = jQuery.extend(true, {}, this._oStepData);
			if (this._oStepData) {
				oModel1.setData({
					"Info": oCopy
				});
			} else {
				oModel1.setData({
					"Info": []
				});
			}
			var modeModel = new sap.ui.model.json.JSONModel();
			modeModel.setProperty("/mode", "edit");
			oTable.setModel(modeModel, "tcMode");
			oTable.setModel(oModel1, "urlParam");
		},

		GetUrlParameters: function() {
			var info;
			if (!this._oInfoDialog3) {
				this._oInfoDialog3 = sap.ui.xmlfragment("startv2appli.fragment.UrlParametersDialog", this);
			}
			jQuery.sap.syncStyleClass("sapUiSizeCompact", this.getView(), this._oInfoDialog3);
			this.getView().addDependent(this._oInfoDialog3);
			var oTable = sap.ui.getCore().byId("activityListEditTable1");
			var oModel1 = new sap.ui.model.json.JSONModel();
			var oTestDetails = this.getView().getModel("testcaseDetailsModel");
			if (!oTestDetails) {
				MessageBox.error("Testcase details unknown. Please reload and try again!");
				return;
			}
			var oCopy = jQuery.extend(true, {}, this._stepData);
			if (this._stepData) {
				info = oCopy;
			} else {
				var sVariantXml = oTestDetails.getProperty("/variantXml");
				var stepData;
				if (sVariantXml) {
					try {
						stepData = this.XMLUtils.parseTCXML(decodeURIComponent(atob(sVariantXml)));
					} catch (e) {
						stepData = this.XMLUtils.parseTCXML(atob(sVariantXml));
					}
				} else {
					MessageBox.error("Invalid test case!");
					return;
				}
				info = stepData.testData.finalParameter;
			}
			var sMode = this.oViewModel.getProperty("/mode");
			var modeModel = new sap.ui.model.json.JSONModel();
			modeModel.setProperty("/mode", sMode);
			if (info) {
				oModel1.setData({
					"Info": info
				});
			} else {
				oModel1.setData({
					"Info": []
				});
			}
			oTable.setModel(oModel1, "urlParam");
			oTable.setModel(modeModel, "tcMode");
			this._oInfoDialog3.open();
		},
		
		SoftCompHelp: function(){
		//var that = this;
			MessageBox.information(this.resourceBundle.getText("XTXT_SOFT_COMP_INFOR"), {
				actions: [sap.m.MessageBox.Action.OK],
				onClose: function(oAction) {
					
				}
			});	
		},

		closeInfoDialog3: function() {
			this.change = false;
			if (this._oInfoDialog3) {
				this._oInfoDialog3.close();
				this._oInfoDialog3.destroy();
				this._oInfoDialog3 = null;
			}
			if (this._oUrlParamDialog) {
				this._oUrlParamDialog.close();
				this._oUrlParamDialog.destroy();
				this._oUrlParamDialog = null;
			}
			if (this.systemHelpDialog) {
				this.systemHelpDialog.close();
				this.this.systemHelpDialog.destroy();
				this.systemHelpDialog = null;
			}
		}
	});
});