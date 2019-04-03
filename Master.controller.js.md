sap.ui.define([
	"startv2appli/controller/BaseController",
	"sap/ui/model/json/JSONModel",
	"startv2appli/model/formatter",
	"sap/m/MessageToast",
	"sap/m/MessageBox"
], function(BaseController, JSONModel, formatter, MessageToast, MessageBox) {
	"use strict";
	var sBrowser;
	var sIncognito;
	//var sPerf;
	var sLat;
	var sQuit;
	var versionflag1 = false;
	var sConsoleLog;
	var sScreenshot;
	var sAbapExcep;
	var isDetailPageUpdated = false;
	var selectedItem = null;
	var that;

	return BaseController.extend("startv2appli.controller.Master", {
		formatter: formatter,
		_oSTARTTRListDialog: null,
		oUserPrefModel: undefined,
		onInit: function() {
			try {
				that = this;
				// isDetailPageUpdated = false;
				if (!this.oEventBus) {
					this.oEventBus = this.getEventBus();
				}
				var oList = this.getView().byId("master1List");
				var oMasterPage = this.getView().byId("masterPage");
				this.oMasterList = oList;
				this.oMasterPage = oMasterPage;
				this.oInitialLoadFinishedDeferred = jQuery.Deferred();
				this.oEventBus.subscribe("startv2appli.controller.Master", "onNavAfterSave", this.onSaveComplete, this);
				var iOriginalBusyDelay = oList.getBusyIndicatorDelay();
				var oViewModel = this._createViewModel();
				this.oUserPrefModel = new JSONModel({
					browser: "",
					lat: "",
					screenshot: "",
					screenshotValue: "",
					incognito: "",
					abapExceptions: "",
					browserConsoleLog: "",
					setStatus: "",
					quit: ""
				});
				this.setModel(this.oUserPrefModel, "userPrefModel");
				var oTestCaseCreationModel = new JSONModel({
					browser: "",
					ip: "",
					url: "",
					sdc: "",
					rfc: "",
					urlParam: "",
					username: "",
					password: "",
					sUrlTgtSystem: "",
					sUiTech: "04",
					switchState: false,
					testcaseType: "",
					isCRMWebUI: ""
				});
				this.setModel(oViewModel, "masterView");
				var oTestcaseListModel = new JSONModel({});
				oList.setModel(oTestcaseListModel, "mainModel");
				sap.ui.getCore().setModel(oTestCaseCreationModel, "tcCreateModel");
				var oFieldModel = new JSONModel({
					fieldDirty: false,
					editButtonEnabled: true,
					saveButtonVisible: false
				});

				sap.ui.getCore().setModel(oFieldModel, "fieldModel");
				oList.attachEventOnce("updateFinished", function() {
					oViewModel.setProperty("/delay", iOriginalBusyDelay);
					that.oInitialLoadFinishedDeferred.resolve();
					that.oEventBus.publish("Master", "InitialLoadFinished", {
						oListItem: that.oMasterList.getItems()[0]
					});
					that.getRouter().getRoute("main").detachMatched(this._onRouteMatched, this);
				}, this);
				var oListItem = oList.getItems()[0];
				oList.setSelectedItem(oListItem, true);

				this.getRouter().getRoute("main").attachMatched(this._onRouteMatched, this);
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}

		},
		_onRouteMatched: function(oEvent) {
			try {
				if (!this.oMasterPage) {
					this.oMasterPage = that.getView().byId("masterPage");
				}
				this.onRefresh();
				var sName = oEvent.getParameter("name");
				if (sName !== "main") {
					return;
				}
				this.getRouter().myNavToWithoutHash({
					currentView: this.getView(),
					targetViewName: "startv2appli.view.Detail",
					targetViewType: "XML"
				});
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		_createViewModel: function() {
			return new JSONModel({
				isFilterBarVisible: true,
				filterBarLabel: "Filtered by: Testcases (All Testcases)",
				delay: 0,
				title: this.getResourceBundle().getText("masterTitleCount", [0]),
				noDataText: this.getResourceBundle().getText("masterListNoDataText"),
				sortBy: "TestcaseName",
				groupBy: "None"
			});
		},
		onUpdateFinished: function(oEvent) {
			// update the master list object counter after new data is loaded
			var sTitle;
			if (isDetailPageUpdated === false) {
				isDetailPageUpdated = true;
			}
			var aItems = this.oMasterList.getBinding("items");
			if (aItems.isLengthFinal()) {
				sTitle = that.getResourceBundle().getText("masterTitleCount", oEvent.getParameter("total").toString());
				that.getView().getModel("masterView").setProperty("/title", sTitle);
				if (isDetailPageUpdated) {
					this._updateListItemCount(oEvent.getParameter("total"));
				}
				this.byId("pullToRefresh").hide();
			}
			that.getUserPreferences();
		},

		_updateListItemCount: function(iTotalItems) {
			var sTestcaseName, sTestcaseVersion;
			// only update the counter if the length is final

			var searchField = this.getView().byId("masterSearchField");
			if (!searchField.getValue()) {
				var oListItem = this.oMasterList.getItems()[0];
				if (oListItem) {
					isDetailPageUpdated = null;
					sTestcaseName = oListItem.getBindingContext().getProperty("TestcaseName");
					sTestcaseVersion = oListItem.getBindingContext().getProperty("Version");

				} else {
					sTestcaseName = "null";
					sTestcaseVersion = "null";
				}
				this.getRouter().navTo("detail", {
					tcname: sTestcaseName,
					version: sTestcaseVersion
				}, false);

				//	this.getUserPreferences();

			}

		},
		onSaveComplete: function(oChannel, oEventName, oData) {
			try {
				this.onRefresh(oEventName);
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		onRefresh: function(oEvent) {
			var sEventName;
			var splitapp;
			var aItems;
			// var bRefreshed = false;
			// var promise;
			try {
				sEventName = oEvent;
				// oModel = this.oMasterList.getModel("mainModel");
				aItems = this.oMasterList.getBinding("items");
				splitapp = this.getView().getParent().getParent();
				var oRecStatusModel = sap.ui.getCore().getModel("recStatus");
				if (oRecStatusModel) {
					sap.ui.getCore().getModel("recStatus").setProperty("/newTestCase", "false");
				}
				// this.oMasterPage.setBusy(true);
				aItems.refresh(true);
				aItems.attachEventOnce("dataReceived", function(oData) {
					if (oData) {
						// Success
						that.byId("pullToRefresh").hide();
						var oList = that.getView().byId("master1List");
						if (selectedItem === null || sEventName === "onNavAfterSave") {
							selectedItem = oList.getItems()[0];
						}
						oList.setSelectedItem(selectedItem, true);
						var bSame = true;
						// Not really sure how to proceed here, putting a try catch for now
						try {
							var currentTestcaseInMaster = selectedItem.getBindingContext().getProperty("TestcaseName") || selectedItem.getProperty(
								"title");
							var currentTestcaseVersionMaster = selectedItem.getBindingContext().getProperty("Version");
							var currentTestcaseInDetail, currentTestcaseVersionDetail;
							var detailPage = splitapp.getDetailPages()[0];
							if (detailPage) {
								var testcaseDetailsModel = detailPage.getModel("testcaseDetailsModel");
								if (testcaseDetailsModel) {
									currentTestcaseInDetail = testcaseDetailsModel.getProperty("/testcaseName");
									currentTestcaseVersionDetail = testcaseDetailsModel.getProperty("/testcaseVersion");
								}
							}
							bSame = (currentTestcaseInMaster === currentTestcaseInDetail) && (currentTestcaseVersionMaster ===
								currentTestcaseVersionDetail);
							if (sEventName === "onNavAfterSave" && detailPage) {
								var oIconTabBar = detailPage.byId("scriptDetails");
								oIconTabBar.setSelectedKey("Steps");
							}
						} catch (e) {
							jQuery.sap.log.error(e.message);
						}
						if (!bSame) {
							oList.fireSelectionChange({
								listItem: selectedItem
							});
						}
					} else {
						// Error
					}
				}, this);

			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		/**
		 * @Deprecated
		 */
		onSort: function(oEvent) {
			if (!this.oSortDialog) {
				this.oSortDialog = sap.ui.xmlfragment(
					"startv2appli.fragment.sortMasterList",
					this
				);
			}
			this.oSortDialog.open();
		},
		/**
		 * @Deprecated
		 */
		onSortSelect: function(oEvent) {
			var aSorters = [];
			var mParams = oEvent.getParameters();
			try {
				if (mParams.sortItem) {
					var sPath = mParams.sortItem.getKey();
					var bDescending = mParams.sortDescending;
					aSorters.push(new sap.ui.model.Sorter(sPath, bDescending));
					this.oMasterList.getBinding("items").sort(aSorters);
				}
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		/**
		 * @Deprecated
		 */
		onFilter: function(oEvent) {
			if (!this.oFilterDialog) {
				this.oFilterDialog = sap.ui.xmlfragment(
					"startv2appli.fragment.filterMasterList",
					this
				);
				this.getView().addDependent(this.oFilterDialog);
			}
			this.oFilterDialog.open();
		},
		/**
		 * @Deprecated
		 */
		onFilterSelect: function(oEvent) {
			var mParams = oEvent.getParameters();
			var oMasterViewModel = this.getView().getModel("masterView");
			var sFilterText = mParams.filterString;
			if (mParams.filterKeys.hasOwnProperty("User")) {
				this.bUserTestcases = true;
			} else if (mParams.filterKeys.hasOwnProperty("All")) {
				this.bUserTestcases = false;
			} else {
				this.bUserTestcases = false;
			}
			oMasterViewModel.setProperty("/isFilterBarVisible", sFilterText.length > 0);
			oMasterViewModel.setProperty("/filterBarLabel", sFilterText);
		},
		handleViewSettingsDialogButtonPressed: function(oEvent) {
			if (!this._oDialog) {
				this._oDialog = sap.ui.xmlfragment("startv2appli.fragment.MasterListFilterandSort", this);
				this.getView().addDependent(this._oDialog);
			}
			this._oDialog.open("filter");
		},
		handleConfirm: function(oEvent) {
			var aSorters = [],
				aFilters = [];
			var mParams = oEvent.getParameters();
			try {
				var oMasterViewModel = this.getView().getModel("masterView");
				var sFilterText = mParams.filterString;
				oMasterViewModel.setProperty("/isFilterBarVisible", sFilterText.length > 0);
				oMasterViewModel.setProperty("/filterBarLabel", sFilterText);
				if (mParams.sortItem) {
					this.bToBeSorted = true;
					this.sSortPath = mParams.sortItem.getKey();
					this.bSortDescending = mParams.sortDescending;
					aSorters.push(new sap.ui.model.Sorter(this.sSortPath, this.bSortDescending));
					this.oMasterList.getBinding("items").sort(aSorters);
				}
				jQuery.each(mParams.filterKeys, function(sKeyValue, bSelected) {
					var aPathKey = sKeyValue.split("__");
					var sFilterPath = aPathKey[0];
					var sFilterKey = aPathKey[1];
					if (sFilterPath === "CreatedBy") {
						// Add filter for CreatedBy ONLY if filterkey is not empty
						if (sFilterKey) {
							aFilters.push(new sap.ui.model.Filter(sFilterPath, sap.ui.model.FilterOperator.EQ, sFilterKey));
						} else {
							// Do NOT add filter
						}
					} else {
						// Add filters for all other keys even if empty
						aFilters.push(new sap.ui.model.Filter(sFilterPath, sap.ui.model.FilterOperator.EQ, sFilterKey));
					}
				});
				this.oMasterList.getBinding("items").filter(aFilters, "Application");
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},
		handleResetFilter: function(oEvent) {
			var oFilterCompoundKeys = {
				"CreatedBy": {
					CreatedBy__: true
				}
			};
			oEvent.getSource().setSelectedFilterCompoundKeys(oFilterCompoundKeys);
		},
		onSearch: function(oEvent) {
			var sSearchValue = oEvent.getSource().getValue();
			var oFilter, aFilters = [];
			var oBinding = this.oMasterList.getBinding("items");
			if (sSearchValue) {
				sSearchValue = "*" + sSearchValue.toUpperCase().trim() + "*";
				oFilter = new sap.ui.model.Filter("TestcaseName", sap.ui.model.FilterOperator.EQ, sSearchValue);
				aFilters.push(oFilter);
			}
			oBinding.filter(aFilters);
		},
		onSelect: function(oEvent) {
			var oListView;
			var splitApp = that.getView().getParent().getParent();
			oListView = oEvent.getParameter("listItem") || oEvent.getSource();
			selectedItem = oListView;
			try {
				if (this.prevItem === undefined) {
					this.prevItem = selectedItem;
				}
				var oRecStatusModel = sap.ui.getCore().getModel("recStatus");
				if (oRecStatusModel && oRecStatusModel.getProperty("/newTestCase") === "true") {
					MessageBox.confirm("Unsaved changes will be lost. Do you want to continue?", {
						title: "Leave?",
						onClose: function(oAction) {
							if (oAction === MessageBox.Action.OK) {
								oRecStatusModel.setProperty("/newTestCase", "false");
								splitApp.setBusy(true);
								that.showDetail(oListView);
							} else {
								that.oMasterList.setSelectedItem(that.prevItem, true);
							}
						}
					});
				} else {
					var oViewModel = sap.ui.getCore().getModel("detailViewModel");
					if (oViewModel.getProperty("/mode") === "edit") {
						MessageBox.confirm("All the unsaved changes in the current test case will be lost. Do you want to navigate?", {
							title: "Navigate?",
							onClose: function(oAction) {
								if (oAction === MessageBox.Action.OK) {
									// Show master list back if hidden earlier
									var detailView = splitApp.getDetailPages()[0];
									var toggleButton = detailView.byId("AdditionalColumnsEdit");
									if (splitApp) {
										splitApp.setMode("ShowHideMode");
										if (toggleButton && toggleButton.getPressed()) {
											// Hide additional columns
											toggleButton.firePress();
										}
									}
									splitApp.setBusy(true);
									//Removing the edit lock
									var editTestCaseId = that.prevItem.getBindingContext().getProperty("TestcaseId");
									that.Utils.deleteEditLock(that.getOwnerComponent(), editTestCaseId);

									that.showDetail(oListView);
									that.prevItem = selectedItem;

								} else {
									that.oMasterList.setSelectedItem(that.prevItem, true);
								}
							}
						});
					} else {
						this.prevItem = selectedItem;
						splitApp.setBusy(true);
						this.showDetail(oListView);
					}
				}
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
			}
		},

		handleBrowserChange: function(oEvent) {
			var browser = oEvent.getParameter("selectedItem").getProperty("key");
			if (browser === "IE") {
				try {
					sap.ui.getCore().byId("MessageStrip--MaintainIESettings").setVisible(true);
				} catch (ex) {
					sap.ui.core.Fragment.byId("UserDialog", "UserSettings--MessageStrip--MaintainIESettings").setVisible(true);
				}
			} else {
				try {
					sap.ui.getCore().byId("MessageStrip--MaintainIESettings").setVisible(false);
				} catch (ex1) {
					sap.ui.core.Fragment.byId("UserDialog", "UserSettings--MessageStrip--MaintainIESettings").setVisible(false);
				}
			}
		},
		getUserPreferences: function() {
			var that = this;

			this.getOwnerComponent().getModel().read("/UserPreferencesSet('xyz')", {
				success: function(oData1, Response) {
					//	console.log("getUserpreferences success");
					that.oUserPrefModel.setData(oData1);
					that.updateLATModeInTestCase(oData1.LanguageTest);
					that.updatePERFModeInTestCase(oData1.Performance);
				},
				error: function(error) {
					//console.log("getUserpreferences error" + error.toString());
				}
			});

		},
		updateLATModeInTestCase: function(isLATSettingsEnabled) {
			//console.log("updateLATModeInTestCase" + isLATSettingsEnabled);
			var bLanguageTestEnabled = false;
			if (isLATSettingsEnabled === "X") {
				bLanguageTestEnabled = true;
			}
			//	that.oLanguageTestingEnabled = bLanguageTest;
			//	console.log("	that.oLanguageTestingEnabled " + 	that.oLanguageTestingEnabled);
			var splitApp = that.getView().getParent().getParent();
			var detailPage = splitApp.getDetailPages()[0];
			if (detailPage) {
				//	console.log("details page loaded");
				var testcaseDetailsModel = detailPage.getModel("testcaseDetailsModel");

				if (testcaseDetailsModel) {
					testcaseDetailsModel.setProperty("/isLATSettingsEnabled", bLanguageTestEnabled);
					//console.log("LAT "  + testcaseDetailsModel.getProperty("/isLATSettingsEnabled"));
				}
				detailPage.getController().setLATDetailsForTestCase(that.prevItem.getBindingContext().getProperty("TestcaseId"));
				//	setTimeout(detailPage.getController().setLATDetailsForTestCase,5000);                      

			}
		},
		updatePERFModeInTestCase: function(isPerfSettingsEnabled) {
			var bPerfEnabled = false;
			if (isPerfSettingsEnabled === "X") {
				bPerfEnabled = true;
			}
			var splitApp = that.getView().getParent().getParent();
			var detailPage = splitApp.getDetailPages()[0];
			if (detailPage) {
				var testcaseDetailsModel = detailPage.getModel("testcaseDetailsModel");
				if (testcaseDetailsModel) {
					testcaseDetailsModel.setProperty("/isPerfSettingsEnabled", bPerfEnabled);
				}
				detailPage.getController().setPerfDetailsForTestCase(that.prevItem.getBindingContext().getProperty("TestcaseId"));
			}
		},	
		onUserSettings: function() {
			if (!this.UserDialog) {
				this.UserDialog = sap.ui.xmlfragment("UserDialog",
					"startv2appli.fragment.userSettings",
					this
				);
			}
			this.getOwnerComponent().getModel().read("/UserPreferencesSet('xyz')", {
				success: function(oData1, Response) {
					sBrowser = oData1.Browser;
					sQuit = oData1.QuitOnError;
					sIncognito = oData1.SkipIncognito;
					//sPerf = oData1.Performance;
					if (oData1.LanguageTest) {
						sLat = true;
					} else {
						sLat = false;
					}
					if (oData1.Performance) {
						//sPerf = true;
						sap.ui.core.Fragment.byId("UserDialog", "yesToPerf").setSelected(true);
					} else {
						//sPerf = false;
						sap.ui.core.Fragment.byId("UserDialog", "noToPerf").setSelected(true);
					}						
					sConsoleLog = oData1.AppConsoleLog;
					sScreenshot = oData1.Screenshot;
					sAbapExcep = oData1.AbapExceptions;
					sap.ui.core.Fragment.byId("UserDialog", "incognito").setSelected(sIncognito);
					sap.ui.core.Fragment.byId("UserDialog", "abap_excep").setSelected(sAbapExcep);
					sap.ui.core.Fragment.byId("UserDialog", "lat").setSelected(sLat);
					//sap.ui.getCore().byId("perf").setSelected(sPerf);
					if (!sScreenshot) {
						sScreenshot = "ALWAYS";
					}
					if (sScreenshot === "") {
						sap.ui.core.Fragment.byId("UserDialog", "screenshot").setSelected(true);
						sap.ui.core.Fragment.byId("UserDialog", "onerror").setEnabled(false);
						sap.ui.core.Fragment.byId("UserDialog", "onerror").setSelected(false);
						sap.ui.core.Fragment.byId("UserDialog", "always").setEnabled(false);
						sap.ui.core.Fragment.byId("UserDialog", "always").setSelected(true);
					} else if (sScreenshot === "ONERROR") {
						sap.ui.core.Fragment.byId("UserDialog", "screenshot").setSelected(true);
						sap.ui.core.Fragment.byId("UserDialog", "onerror").setEnabled(true);
						sap.ui.core.Fragment.byId("UserDialog", "always").setEnabled(true);
						sap.ui.core.Fragment.byId("UserDialog", "onerror").setSelected(true);
					} else if (sScreenshot === "ALWAYS") {
						sap.ui.core.Fragment.byId("UserDialog", "screenshot").setSelected(true);
						sap.ui.core.Fragment.byId("UserDialog", "onerror").setEnabled(true);
						sap.ui.core.Fragment.byId("UserDialog", "always").setEnabled(true);
						sap.ui.core.Fragment.byId("UserDialog", "always").setSelected(true);
					}
					if (sConsoleLog === "X") {
						sap.ui.core.Fragment.byId("UserDialog", "console_log").setSelected(true);
						sap.ui.core.Fragment.byId("UserDialog", "set_status").setSelected(false);
						sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").setSelected(false);
						sap.ui.core.Fragment.byId("UserDialog", "set_status").setEnabled(true);
						sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").setEnabled(false);
					} else if (sConsoleLog === "S") {
						sap.ui.core.Fragment.byId("UserDialog", "console_log").setSelected(true);
						sap.ui.core.Fragment.byId("UserDialog", "set_status").setSelected(true);
						sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").setSelected(false);
						sap.ui.core.Fragment.byId("UserDialog", "set_status").setEnabled(true);
						sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").setEnabled(true);
					} else if (sConsoleLog === "Q") {
						sap.ui.core.Fragment.byId("UserDialog", "console_log").setSelected(true);
						sap.ui.core.Fragment.byId("UserDialog", "set_status").setSelected(true);
						sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").setSelected(true);
						sap.ui.core.Fragment.byId("UserDialog", "set_status").setEnabled(true);
						sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").setEnabled(true);
					} else {
						sap.ui.core.Fragment.byId("UserDialog", "console_log").setSelected(false);
						sap.ui.core.Fragment.byId("UserDialog", "set_status").setSelected(false);
						sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").setSelected(false);
						sap.ui.core.Fragment.byId("UserDialog", "set_status").setEnabled(false);
						sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").setEnabled(false);
					}

					var key;
					switch (sBrowser.toLowerCase()) {
						case "iexplorer":
							key = "IE";
							sap.ui.core.Fragment.byId("UserDialog", "UserSettings--MessageStrip--MaintainIESettings").setVisible(true);
							break;
						case "firefox":
							sap.ui.core.Fragment.byId("UserDialog", "UserSettings--MessageStrip--MaintainIESettings").setVisible(false);
							key = "Firefox";
							break;
							//case "android-chrome":
							//	key = "Android_Chrome";
							//	break;
						default:
							sap.ui.core.Fragment.byId("UserDialog", "UserSettings--MessageStrip--MaintainIESettings").setVisible(false);
							key = "Chrome";
							break;
					}
					sap.ui.core.Fragment.byId("UserDialog", "browser").setSelectedKey(key);
				},
				error: function(error) {
					var oUserPrefData = {};
					oUserPrefData.LanguageTest = "";
					oUserPrefData.Username = "xyz";
					oUserPrefData.Browser = "Chrome";
					oUserPrefData.Performance = false;
					oUserPrefData.AppConsoleLog = "";
					oUserPrefData.AbapExceptions = false;
					oUserPrefData.QuitOnError = false;
					oUserPrefData.SkipIncognito = false;
					oUserPrefData.Screenshot = "ALWAYS";
					oUserPrefData.Others = "";
					oUserPrefData.JavaParser = false;
					oUserPrefData.JsRecording = true;

					that.getOwnerComponent().getModel().create("/UserPreferencesSet", oUserPrefData, {
						merge: true,
						success: function() {
							//console.log("User preferences created successfully");
							//sap.m.MessageToast.show("User Preferences created successfully");
						},
						error: function(oError) {
							var sResponseMessage = that.Utils.getErrorMessage(oError);
							sap.m.MessageToast.show(sResponseMessage);
						}
					});
					/*	var sResponseMessage = that.Utils.getErrorMessage(error);
						sap.m.MessageToast.show(sResponseMessage);*/
				}
			});
			this.UserDialog.open();
		},

		onCheckBoxSelect: function(oControlEvent) {
			var oUserPrefModel = new JSONModel({
				browser: sap.ui.core.Fragment.byId("UserDialog", "browser").getSelectedKey(),
				lat: sap.ui.core.Fragment.byId("UserDialog", "lat").getProperty("selected"),
				screenshot: sap.ui.core.Fragment.byId("UserDialog", "screenshot").getProperty("selected"),
				incognito: sap.ui.core.Fragment.byId("UserDialog", "incognito").getProperty("selected"),
				abapExceptions: sap.ui.core.Fragment.byId("UserDialog", "abap_excep").getProperty("selected"),
				browserConsoleLog: sap.ui.core.Fragment.byId("UserDialog", "console_log").getProperty("selected"),
				setStatus: sap.ui.core.Fragment.byId("UserDialog", "set_status").getProperty("selected"),
				quit: sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").getProperty("selected")
			});
			sap.ui.getCore().setModel(oUserPrefModel, "userPrefModel");

			if (sap.ui.core.Fragment.byId("UserDialog", "console_log").getProperty("selected") === false) {
				sap.ui.core.Fragment.byId("UserDialog", "set_status").setSelected(false);
				sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").setSelected(false);
			} else if (sap.ui.core.Fragment.byId("UserDialog", "set_status").getProperty("selected") === false) {
				sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").setSelected(false);
			}

		},

		onSaveUserSettings: function() {
			var oUserPrefData = {};
			//oUserPrefData.Browser = sap.ui.getCore().byId("browser").getSelectedKey();
			oUserPrefData.Browser = sap.ui.core.Fragment.byId("UserDialog", "browser").getSelectedKey();
			if (oUserPrefData.Browser === "IE") {
				oUserPrefData.Browser = "IExplorer";
			}

			if (oUserPrefData.Browser === "Android_Chrome") {
				oUserPrefData.Browser = "ANDROID-CHROME";
			}
			//oUserPrefData.JsRecording = true;
			// oUserPrefData.Performance    = sap.ui.getCore().byId("perf").getProperty('selected');
			if ((sap.ui.core.Fragment.byId("UserDialog", "lat").getProperty("selected") === true))
				oUserPrefData.LanguageTest = "X";
			else
				oUserPrefData.LanguageTest = "";
			if ((sap.ui.core.Fragment.byId("UserDialog", "yesToPerf").getProperty("selected") === true))
				oUserPrefData.Performance = true;
			else
				oUserPrefData.Performance = false;					
			if (sap.ui.core.Fragment.byId("UserDialog", "console_log").getProperty("selected") === true &&
				sap.ui.core.Fragment.byId("UserDialog", "set_status").getProperty("selected") === false)
				oUserPrefData.AppConsoleLog = "X";
			else if (sap.ui.core.Fragment.byId("UserDialog", "console_log").getProperty("selected") === true &&
				sap.ui.core.Fragment.byId("UserDialog", "set_status").getProperty("selected") === true &&
				sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").getProperty("selected") === false)
				oUserPrefData.AppConsoleLog = "S";
			else if (sap.ui.core.Fragment.byId("UserDialog", "console_log").getProperty("selected") === true &&
				sap.ui.core.Fragment.byId("UserDialog", "set_status").getProperty("selected") === true &&
				sap.ui.core.Fragment.byId("UserDialog", "set_status_quit").getProperty("selected") === true)
				oUserPrefData.AppConsoleLog = "Q";
			else
				oUserPrefData.AppConsoleLog = "";

			oUserPrefData.AbapExceptions = sap.ui.core.Fragment.byId("UserDialog", "abap_excep").getProperty("selected");
			oUserPrefData.SkipIncognito = sap.ui.core.Fragment.byId("UserDialog", "incognito").getProperty("selected");
			if (sap.ui.core.Fragment.byId("UserDialog", "screenshot").getProperty("selected") === false)
				oUserPrefData.Screenshot = "";
			else if (sap.ui.core.Fragment.byId("UserDialog", "screenshot").getProperty("selected") === true && sap.ui.core.Fragment.byId(
					"UserDialog", "onerror").getProperty(
					'selected') === false)
				oUserPrefData.Screenshot = "ALWAYS";
			else if (sap.ui.core.Fragment.byId("UserDialog", "screenshot").getProperty("selected") === true && sap.ui.core.Fragment.byId(
					"UserDialog", "onerror").getProperty(
					'selected') === true)
				oUserPrefData.Screenshot = "ONERROR";

			this.getOwnerComponent().getModel().update("/UserPreferencesSet('xyz')", oUserPrefData, {
				merge: true,
				success: function() {

					sap.m.MessageToast.show("User Preferences saved successfully");
					that.oUserPrefModel.setData(oUserPrefData);
					that.updateLATModeInTestCase(oUserPrefData.LanguageTest);
					that.updatePERFModeInTestCase(oUserPrefData.Performance);

				},
				error: function(oError) {
					var sResponseMessage = that.Utils.getErrorMessage(oError);
					sap.m.MessageToast.show(sResponseMessage);
				}
			});
			this.UserDialog.close();
		},

		onCancelUserSettings: function() {
			this.UserDialog.close();
		},

		showDetail: function(oItem) {
			var bReplace = sap.ui.Device.system.phone;
			var splitApp = that.getView().getParent().getParent();
			try {
				this.getRouter().navTo("detail", {
					tcname: oItem.getBindingContext().getProperty("TestcaseName"),
					version: oItem.getBindingContext().getProperty("Version")
				}, bReplace);
			} catch (e) {
				jQuery.sap.log.error("An exception occured: " + e.message);
				splitApp.setBusy(false);
			}
		},
		handleTransportRelease: function(oEvent) {
			if (!this._oSTARTTRListDialog) {
				this._oSTARTTRListDialog = sap.ui.xmlfragment("trFragmentId",
					"startv2appli.fragment.STARTTRList",
					this
				);
			}
			if (this._oSTARTTRListDialog.isOpen() === null) {
				this._oSTARTTRListDialog = sap.ui.xmlfragment("trFragmentId",
					"startv2appli.fragment.STARTTRList",
					this
				);
			} else if (!this._oSTARTTRListDialog.isOpen()) {
				this._oSTARTTRListDialog.open();
			}
		},
		onTRDialogCancelled: function(oEvent) {
			if (this._oSTARTTRListDialog) {
				this._oSTARTTRListDialog.close();
			}
		},
		onBeforeOpen: function(oEvent) {
			var openTranspotModel = new sap.ui.model.json.JSONModel();
			that.getOwnerComponent().getModel().read("/TransportRequestsSet", {
				async: true,
				success: function(oData, Response) {
					openTranspotModel.setData(oData);
					sap.ui.core.Fragment.byId("trFragmentId", "trOpenReqTable").setBusy(false);
					sap.ui.core.Fragment.byId("trFragmentId", "trOpenReqTable").getModel("openTranspotModel").setData(oData);
					sap.ui.core.Fragment.byId("trFragmentId", "trOpenReqTable").getModel("openTranspotModel").refresh(true);
				},
				error: function(oError) {
					MessageBox.error("Service Down");
					sap.ui.core.Fragment.byId("trFragmentId", "trOpenReqTable").setBusy(false);
				}
			});
			var releasedTranspotModel = new sap.ui.model.json.JSONModel();
			var filter = new sap.ui.model.Filter("Trstatus", sap.ui.model.FilterOperator.EQ, "R");
			var oFilters = [filter];
			that.getOwnerComponent().getModel().read("/TransportRequestsSet", {
				async: true,
				filters: oFilters,
				success: function(oData, Response) {
					releasedTranspotModel.setData(oData);
					sap.ui.core.Fragment.byId("trFragmentId", "trReleasedReqTable").setBusy(false);
					sap.ui.core.Fragment.byId("trFragmentId", "trReleasedReqTable").getModel("releasedTranspotModel").setData(oData);
					sap.ui.core.Fragment.byId("trFragmentId", "trReleasedReqTable").getModel("releasedTranspotModel").refresh(true);
				},
				error: function(oError) {
					MessageBox.error("Service Down");
					sap.ui.core.Fragment.byId("trFragmentId", "trReleasedReqTable").setBusy(false);
				}
			});
			if (oEvent) {
				this._oSTARTTRListDialog = oEvent.getSource();
				this._oSTARTTRListDialog.setModel(openTranspotModel, "openTranspotModel");
				this._oSTARTTRListDialog.setModel(releasedTranspotModel, "releasedTranspotModel");
			}

		},
		onReleaseTransport: function(oEvent) {
			sap.ui.core.Fragment.byId("trFragmentId", "trOpenReqTable").setBusy(true);
			sap.ui.core.Fragment.byId("trFragmentId", "trReleasedReqTable").setBusy(true);
			var TR_NO = oEvent.getSource().getBindingContext("openTranspotModel").getProperty("Trkorr");
			var entitySet = "/TransportRequestsSet(Trkorr='" + TR_NO + "')";
			that.getOwnerComponent().getModel().remove(entitySet, {
				async: true,
				success: function(oData, Response) {
					sap.m.MessageToast.show("Transport No: " + TR_NO + " is released");
					that.getView().getController().onBeforeOpen();
				},
				error: function(oError) {
					MessageBox.error("Error in releasing transport");
					that.getView().getController().onBeforeOpen();
				}
			});
		},

		onCreateTC: function(oEvent) {
			if (!this._oCreateDialog) {
				this._oCreateDialog = sap.ui.xmlfragment(
					"startv2appli.fragment.CreateTestcase",
					this
				);
			}
			var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
			var splitApp = that.getView().getParent().getParent();
			splitApp.setBusy(true);

			that.getOwnerComponent().getModel().read("/UserPreferencesSet('xyz')", {
				success: function(oData1, Response) {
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
					oTestCaseCreationModel.setProperty("/browser", key);
					that._oCreateDialog.open();
					splitApp.setBusy(false);
				},
				error: function(error) {
					var sResponseMessage = that.Utils.getErrorMessage(error);
					if (sResponseMessage.indexOf("Resource not found for segment 'UserPreferences'") !== -1) {
						sResponseMessage =
							"As you are a new START user , please set your user preferences from the 'User Preferences' settings and proceed with recording.";
					}
					MessageBox.error(sResponseMessage, {
						title: "New START User",
						onClose: null,
						styleClass: "",
						initialFocus: null,
						textDirection: sap.ui.core.TextDirection.Inherit
					});
					splitApp.setBusy(false);
				}
			});
		},

		onStartRecType: function() {
			var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
			var testcaseType = oTestCaseCreationModel.getProperty("/testcaseType");
			switch (testcaseType.toUpperCase()) {
				case "MANUAL":
					this.onManualTestcase();
					break;
				case "UPLOADXML":
					this.onUploadXML();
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

		/*createTCRFCValueHelp: function(oEvent) {
			if(versionflag1)
			{
			this.handleRFCValueHelp();
			}
			else{
				this.onTGTSYSHelp(oEvent);                         
			}
			
		},*/

		onTestcaseTypeSelect: function(oEvent) {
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
					sap.ui.getCore().getModel("tcCreateModel").setProperty("/testcaseType", "Uploadxml");
					sap.ui.getCore().getModel("tcCreateModel").setProperty("/isCRMWebUI", "");
					break;
				case 4:
					sap.ui.getCore().getModel("tcCreateModel").setProperty("/testcaseType", "NonStart");
					break;
			}
		},
		onManualTestcase: function() {
			try {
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
				jQuery.each(aUrlParams, function(iIndex, oParameter) {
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
				var sRecXml = btoa(sVariantXml);
				var oSelectedItem = this.oMasterList.getSelectedItem();
				var oOriginalTcName = "";
				var oOriginalTcVersion = "";
				if (!oSelectedItem) {
					oSelectedItem = this.oMasterList.getItems()[0];
				}
				if (oSelectedItem) {
					oOriginalTcName = oSelectedItem.getBindingContext().getProperty("TestcaseName");
					oOriginalTcVersion = oSelectedItem.getBindingContext().getProperty("Version");
				}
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
				jQuery.sap.delayedCall(1000, this, function() {
					that.oEventBus.publish("startv2appli.controller.saveTestcase", "onNavigateAfterRecord", oSaveData);
				});
				// sap.m.MessageToast.show("Step Added successfully");
				this.getView().setModel(null, "manualSteps");
				// this.onCancelAddManual();
				if (this._oCreateDialog) {
					// var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
					// this.clearModel(oTestCaseCreationModel);
					this._oCreateDialog.destroy();
					this._oCreateDialog = null;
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
		// onManualTestcase: function(oEvent) {
		// 	if (this._oCreateDialog.isOpen()) {
		// 		this._oCreateDialog.close();
		// 	}
		// 	try {
		// 		if (!this.manualStepDialog) {
		// 			this.manualStepDialog = sap.ui.xmlfragment("startv2appli.fragment.ManualTestCase", this);
		// 			this.getView().addDependent(this.manualStepDialog);
		// 			this.manualStepDialog.open();
		// 			var oManualStepsModel = new JSONModel({
		// 				"stepDisplayType": "",
		// 				"Step_No": "",
		// 				"Step_Description": "",
		// 				"name": "",
		// 				"nearby": "",
		// 				"value": "",
		// 				"optionalStep": "",
		// 				"importParameter": "",
		// 				"timestamp": "",
		// 				"toggleFeature": "",
		// 				"comment": "",
		// 				"toggleState": "",
		// 				"UICheck": "Visible",
		// 				"exportParameter": "",
		// 				"ID": "",
		// 				"label": "",
		// 				"stepType": "",
		// 				"perfOn": "",
		// 				"formula": "equals",
		// 				"objectRepository": "",
		// 				"xpath": "",
		// 				"nodeKey": "",
		// 				"action": "Click",
		// 				"check": "",
		// 				"checkParameter": "",
		// 				"formulaName": "",
		// 				"changeable": "",
		// 				"isInSAP": "",
		// 				"isTable": "",
		// 				"UITech": "",
		// 				"techObj": "",
		// 				"serviceName": "",
		// 				"entitySetName": "",
		// 				"property1": "",
		// 				"property2": "",
		// 				"property3": "",
		// 				"filter1": "",
		// 				"filter2": "",
		// 				"nonStart": "",
		// 				"groupName": ""
		// 			});
		// 			this.getView().setModel(oManualStepsModel, "manualSteps");
		// 		}
		// 	} catch (e) {
		// 		jQuery.sap.log.error(e.message);
		// 	}
		// },
		onAddManualSteps: function(oEvent) {
			var oManualStep;
			var sUiTech;
			var oTestcaseDetailsModel;
			var sId;
			var sLabel;
			var sXpath;
			var valueCheck;
			oTestcaseDetailsModel = this.oTestcaseDetailsModel;
			oManualStep = this.getView().getModel("manualSteps");
			var action = oManualStep.getProperty("/action");
			sId = oManualStep.getProperty("/ID");
			sLabel = oManualStep.getProperty("/label");
			sXpath = oManualStep.getProperty("/xpath");
			if (sId === "" && sLabel === "" && sXpath === "") {
				MessageBox.alert("Please enter either the Id, Label or Xpath.", {
					title: "Invalid Entry"
				});
				return;
			}
			oManualStep.setProperty("/stepType", "CustomControl");
			switch (action.toUpperCase()) {
				case "CLICK":
					oManualStep.setProperty("/stepDisplayType", "Manual Step-Click");
					oManualStep.setProperty("/UICheck", "");
					oManualStep.setProperty("/formula", "");
					oManualStep.setProperty("/stepType", "CustomControlClick");
					break;
				case "FIELD":
					oManualStep.setProperty("/stepDisplayType", "Manual Step-Input");
					oManualStep.setProperty("/UICheck", "");
					oManualStep.setProperty("/formula", "");
					oManualStep.setProperty("/stepType", "CustomControlField");
					break;
				case "HOVER":
					oManualStep.setProperty("/action", "FIELD");
					oManualStep.setProperty("/stepDisplayType", "Manual Step-Hover");
					oManualStep.setProperty("/UICheck", "");
					oManualStep.setProperty("/formula", "");
					oManualStep.setProperty("/stepType", "CustomControlHover");
					break;
				case "READ":
					oManualStep.setProperty("/action", "FIELD");
					oManualStep.setProperty("/stepDisplayType", "Manual Step-Read");
					oManualStep.setProperty("/UICheck", "");
					oManualStep.setProperty("/formula", "");
					oManualStep.setProperty("/stepType", "CustomControlExport");
					break;
				case "VCHECK":
					oManualStep.setProperty("/action", "FIELD");
					valueCheck = oManualStep.getProperty("/value");
					oManualStep.setProperty("/check", valueCheck);
					oManualStep.setProperty("/stepDisplayType", "Manual Step-Check");
					oManualStep.setProperty("/UICheck", "");
					oManualStep.setProperty("/stepType", "CustomControlCheck");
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
					break;
				case "ENTER":
					oManualStep.setProperty("/stepDisplayType", "Manual Step-Key Press");
					oManualStep.setProperty("/UICheck", "");
					oManualStep.setProperty("/formula", "");
					oManualStep.setProperty("/action", "CLICK");
					oManualStep.setProperty("/stepType", "CustomEnter");
					break;
			}
			sUiTech = "04";
			oManualStep.setProperty("/UITech", sUiTech);
			if (sUiTech === "06") {
				oManualStep.setProperty("/nearby", "Previous: &~&;Next: &~&");
				oManualStep.setProperty("/objectRepository", "ClassName: ;TagName: ;MouseEvent: LeftClick;FrameHierarchy: ;newWindow: 1;lsdata: ");
			} else if (sUiTech === "07") {
				oManualStep.setProperty("/nearby", "{\"NEXT\":\"\",\"PREVIOUS\":\"\"}");
				oManualStep.setProperty("/objectRepository", "{\"TAGNAME\":\"\",\"TITLE\":\"\",\"CLASSNAME\":\"\",\"AREAFRAMENAME\":\"\"}");
			} else {
				oManualStep.setProperty("/nearby", "Previous: &~&;Next: &~&");
				oManualStep.setProperty("/objectRepository",
					"ClassName: ;TagName: ;MouseEvent: LeftClick;FrameHierarchy: topwindow;nearByIndex: 1;newWindow: 1");
			}
			var key = oManualStep.getProperty("/formula");
			switch (key.toUpperCase()) {
				case "EQUALS":
					this.getView().getModel("manualSteps").setProperty("/formulaName", "$CHECK[Equals]");
					this.getView().getModel("manualSteps").setProperty("/formula", "$CHECK[Equals]");
					break;
				case "NOTEQUALS":
					this.getView().getModel("manualSteps").setProperty("/formulaName", "$CHECK[Not Equals]");
					this.getView().getModel("manualSteps").setProperty("/formula", "$CHECK[Not Equals]");
					break;
				case "CONTAINS":
					this.getView().getModel("manualSteps").setProperty("/formulaName", "$CHECK[Contains]");
					this.getView().getModel("manualSteps").setProperty("/formula", "$CHECK[Contains]");
					break;
				case "NOTCONTAINS":
					this.getView().getModel("manualSteps").setProperty("/formulaName", "$CHECK[Not Contains]");
					this.getView().getModel("manualSteps").setProperty("/formula", "$CHECK[Not Contains]");
					break;
				case "ISEMPTY":
					this.getView().getModel("manualSteps").setProperty("/formulaName", "$CHECK[Is Empty]");
					this.getView().getModel("manualSteps").setProperty("/formula", "$CHECK[Is Empty]");
					break;
				case "NOTEMPTY":
					this.getView().getModel("manualSteps").setProperty("/formulaName", "$CHECK[Is Not Empty]");
					this.getView().getModel("manualSteps").setProperty("/formula", "$CHECK[Is Not Empty]");
					break;
			}
			try {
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
				jQuery.each(aUrlParams, function(iIndex, oParameter) {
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
				var sVariantXml = this.XMLUtils.formXML(oManualStepsArr, sUrl, "", "00", "");
				var sRecXml = btoa(sVariantXml);
				var oSelectedItem = this.oMasterList.getSelectedItem();
				var oOriginalTcName = "";
				var oOriginalTcVersion = "";
				if (!oSelectedItem) {
					oSelectedItem = this.oMasterList.getItems()[0];
				}
				if (oSelectedItem) {
					oOriginalTcName = oSelectedItem.getBindingContext().getProperty("TestcaseName");
					oOriginalTcVersion = oSelectedItem.getBindingContext().getProperty("Version");
				}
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
				jQuery.sap.delayedCall(1000, this, function() {
					that.oEventBus.publish("startv2appli.controller.saveTestcase", "onNavigateAfterRecord", oSaveData);
				});
				// sap.m.MessageToast.show("Step Added successfully");
				this.getView().setModel(null, "manualSteps");
				this.onCancelAddManual();
				if (this._oCreateDialog) {
					var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
					this.clearModel(oTestCaseCreationModel);
					this._oCreateDialog.destroy();
					this._oCreateDialog = null;
					this._oStepData = null;
				}
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		onCancelAddManual: function(oEvent) {
			this.manualStepDialog.close();
			this.manualStepDialog.destroy();
			this.manualStepDialog = null;
		},
		onActionChange: function(oEvent) {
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
				"nonStart": "",
				"groupName": ""
			});
			var sAction = oEvent.getSource().getProperty("selectedKey");
			oManualStepsModel.setProperty("/action", sAction);
			this.getView().setModel(oManualStepsModel, "manualSteps");
		},
		onNonStartTestcase: function() {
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
				if (this._oCreateDialog.isOpen()) {
					this._oCreateDialog.close();
				}
				var sSdc = oTestCaseCreationModel.getProperty("/sdc");
				var sTargetsystem = oTestCaseCreationModel.getProperty("/rfc");
				// sUrl = btoa(sUrl); //url encoded to base64
				var aUrlParams = oTestCaseCreationModel.getProperty("/urlParam");
				jQuery.each(aUrlParams, function(iIndex, oParameter) {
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
				var sRecXml = btoa(sVariantXml);
				var oSelectedItem = this.oMasterList.getSelectedItem();
				var oOriginalTcName = "";
				var oOriginalTcVersion = "";
				if (!oSelectedItem) {
					oSelectedItem = this.oMasterList.getItems()[0];
				}
				if (oSelectedItem) {
					oOriginalTcName = oSelectedItem.getBindingContext().getProperty("TestcaseName");
					oOriginalTcVersion = oSelectedItem.getBindingContext().getProperty("Version");
				}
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
				jQuery.sap.delayedCall(1000, this, function() {
					that.oEventBus.publish("startv2appli.controller.saveTestcase", "onNavigateAfterRecord", oSaveData);
				});
				// sap.m.MessageToast.show("Step Added successfully");
				this.getView().setModel(null, "manualSteps");
				if (this._oCreateDialog) {
					this._oCreateDialog.destroy();
					this._oCreateDialog = null;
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
		onStartRec: function() {
			var sTcGuid;
			var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
			var createData = {};
			var sRecXml;
			var sUrl;
			var oSelectedItem = this.oMasterList.getSelectedItem();
			var oOriginalTcName = "";
			var oOriginalTcVersion = "";
			var oSaveData = {};
			var oUrlData;
			if (!oSelectedItem) {
				oSelectedItem = this.oMasterList.getItems()[0];
			}
			if (oSelectedItem) {
				oOriginalTcName = oSelectedItem.getBindingContext().getProperty("TestcaseName");
				oOriginalTcVersion = oSelectedItem.getBindingContext().getProperty("Version");
			}
			this._oCreateDialog.setBusy(true);
			sUrl = oTestCaseCreationModel.getProperty("/url");
			if (!sUrl) {
				sUrl = oTestCaseCreationModel.getProperty("/sUrlTgtSystem");
			}

			function pollForRecordingXML(startTime, tempXmlUrl, sIntervalId) {
				that.getOwnerComponent().getModel().read(tempXmlUrl, {
					async: true,
					success: function(oData, oResponse) {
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
							that.onCancelRec();
							var oRecData = that.XMLUtils.parseTCXML(oData.VariantXml);
							if (oRecData.testStepsModel.length === 0) {
								MessageBox.error("No steps were recorded");
								return;
							}
							var sTestData = oRecData.testData;
							var oRecTime = sTestData.recTime;
							var sTime = oRecTime.substring(0, oRecTime.indexOf("ms"));
							var sRecTime = "Recording Done. Time Taken = " + that.getRecTime(sTime);
							that.getRouter().navTo("saveTestcase", {
								type: "Create"
							}, true);
							//  that.oEventBus.publish("startv2appli.controller.saveTestcase", "onNavigateAfterRecord", oSaveData);
							jQuery.sap.delayedCall(1000, this, function() {
								sap.m.MessageToast.show(sRecTime, {
									duration: 6000
								});
								that.oEventBus.publish("startv2appli.controller.saveTestcase", "onNavigateAfterRecord", oSaveData);
							});
						}
					},
					error: function(oError) {}
				});
				// Uncomment the following snippet if a timeout is required for recording
				/*if ((Date.now() - startTime) > 180000) {
					jQuery.sap.clearIntervalCall(sIntervalId);
					that.onCancelRec();
				}*/
			}

			function getRecXML() {
				that.getOwnerComponent().getModel().create("/RecTestcaseSet", oUrlData, {
					async: true,
					success: function(oData, oResponse) {
						sTcGuid = oData.TcId;
						/*if (!sTcGuid) {
							sTcGuid = oData.RecordingId;
						}*/
						var startTime = Date.now();
						var tempXmlUrl = "/TestcaseXML_TempSet(TcRecId='" + sTcGuid + "')";
						var sIntervalId = jQuery.sap.intervalCall(6000, this, function() {
							pollForRecordingXML(startTime, tempXmlUrl, sIntervalId);
						});
					},
					error: function(oError) {
						that.getOwnerComponent().getModel().setUseBatch(true);
						var sResponseMessage = that.Utils.getErrorMessage(oError);
						sap.m.MessageToast.show(sResponseMessage);
						that.onCancelRec();
					}
				});
			}

			this.oModel = this.getOwnerComponent().getModel();
			this.oModel.setUseBatch(false);
			this.oModel.read("/ServerStatusCheckSet(Status='X')", {
				success: function(oData, oResponse) {
					if (oData.Status.toLowerCase() === "f") {
						that._oCreateDialog.setBusy(false);
						MessageBox.error(
							new sap.m.FormattedText({
								htmlText: "START 2.0 service is not up and running. Please follow the installation process mentioned in the <a href='https://wiki.wdf.sap.corp/wiki/display/STARTtool/START+Installation'>START 2.0 Wiki</a>."
							})
						);
						that.getOwnerComponent().getModel().setUseBatch(true);
						return;
					} else if (oData.Status.toLowerCase() === "t") {
						createData.Ip = "";
						// createData.Ip = "10.52.238.52";
						// createData.Ip = "10.52.232.63";
						createData.Sdc = oTestCaseCreationModel.getProperty("/sdc");
						createData.Targetsystem = oTestCaseCreationModel.getProperty("/rfc");
						createData.Url = btoa(sUrl); //url encoded to base64

						var aUrlParams = oTestCaseCreationModel.getProperty("/urlParam");
						createData.UrlParam = "";
						jQuery.each(aUrlParams, function(iIndex, oParameter) {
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
						createData.UrlParam = btoa(createData.UrlParam); //url parameters encoded to base 64
						createData.autoLogin = oTestCaseCreationModel.getProperty("/autoLogin");
						createData.isCRM = oTestCaseCreationModel.getProperty("/isCRMWebUI");
						oUrlData = {
							"Ip": createData.Ip,
							"Sdc": createData.Sdc,
							"Targetsystem": createData.Targetsystem,
							"Url": createData.Url,
							"UrlParam": createData.UrlParam,
							"Autologin": createData.autoLogin,
							"Crmwebui": createData.isCRM,
							"Browser": oTestCaseCreationModel.getProperty("/browser")
						};
						that._oStepData = null;
						jQuery.sap.delayedCall(1000, that, function() {
							that.getOwnerComponent().getModel().setUseBatch(false);
							getRecXML();
						});
					}
				},
				error: function(oData, oResponse) {
					that._oCreateDialog.setBusy(false);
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
		getRecTime: function(sValue) {
			var seconds = (sValue / 1000).toFixed(0);
			if (seconds > 59) {
				seconds = ((sValue % 60000) / 1000).toFixed(0);
				var minutes = Math.floor(sValue / 60000);
				if (minutes > 59) {
					var hours = parseInt(((sValue / 1000) / 3600), 10);
					return hours + " hour(s) " + minutes + " minute(s) " + (seconds < 10 ? "0" : "") + seconds + " second(s)";
				} else {
					return minutes + " minutes(s) " + (seconds < 10 ? "0" : "") + seconds + " second(s)";
				}
			} else {
				return (seconds < 10 ? "0" : "") + seconds + " second(s)";
			}
		},
		onCancelRec: function() {
			var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
			this._oCreateDialog.setBusy(false);
			this.clearModel(oTestCaseCreationModel);
			this._oCreateDialog.close();
			this._oCreateDialog.destroy();
			this._oCreateDialog = null;
			this._oStepData = null;
			if (this.systemHelpDialog) {
				this.systemHelpDialog.destroy();
				this.systemHelpDialog = null;
			}
		},

		/*	savebtnenb: function()
			{
				var that=this;
					var sTestcaseName = this.oTestCaseSaveModel.getProperty("/sTestcaseName");
				var sTestcasedesc = this.oTestCaseSaveModel.getProperty("/sTestcaseDescription");
				formatter.createButtonEnabled(sTestcaseName,sTestcasedesc); 
				formatter.createButtonEnabled2();                         
				
			},*/
		onNavtoSTARTProcess: function(oEvent) {

			//get host name
			var hostname = window.location.origin;
			var startprocessurl = hostname + '/sap/bc/ui5_ui5/sap/startprocess/index.html?sap-client=000&sap-ui-language=EN';
			window.open(startprocessurl);
		},
		onUploadXML: function() {
			var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
			var oSaveData = {};
			var sUrl = oTestCaseCreationModel.getProperty("/url");
			if (!sUrl) {
				sUrl = oTestCaseCreationModel.getProperty("/sUrlTgtSystem");
			}
			var sSdc = oTestCaseCreationModel.getProperty("/sdc");
			var sTargetsystem = oTestCaseCreationModel.getProperty("/rfc");
			oSaveData.sdc = sSdc;
			oSaveData.targetSystem = sTargetsystem;
			oSaveData.mode = "upload";
			this.getRouter().navTo("saveTestcase", {
				type: "Create"
			}, true);
			jQuery.sap.delayedCall(1000, this, function() {
				this.oEventBus.publish("startv2appli.controller.saveTestcase", "onNavigateAfterRecord", oSaveData);
			});
			//this.getView().setModel(null, "Uploadxmlsteps");
			if (this._oCreateDialog) {
				this._oCreateDialog.destroy();
				this._oCreateDialog = null;
				this._oStepData = null;
				if (this.sdcHelpDialog) {
					this.sdcHelpDialog.destroy();
					this.sdcHelpDialog = null;
				}
			}

		},

		autoLoginInfoCRM: function(oEvent) {
			MessageBox.information("Auto Login for CRM is not supported");
		}

		/*		handleUrlParams: function() {
					if (!this._oUrlParamDialog) {
						this._oUrlParamDialog = sap.ui.xmlfragment(
							"startv2appli.fragment.UrlParamsForRecDialog",
							this
						);
					}
					if (!this._oUrlParamDialog.isOpen()) {
						this._oUrlParamDialog.open();
					}
					var oTable = sap.ui.getCore().byId("activityListEditTable2");
					var oModel1 = new sap.ui.model.json.JSONModel();
					if (this._oStepData) {
						oModel1.setData({
							"Info": this._oStepData
						});
					} else {
						oModel1.setData({
							"Info": []
						});
					}
					oTable.setModel(oModel1);
				},

				AddParameters: function() {
					var oTable = sap.ui.getCore().byId("activityListEditTable2");
					this.urlitems = oTable.getModel().getData().Info;
					oTable.getModel().getData().Info[this.urlitems.length] = {
						"TestplanName": "",
						"urlvalue": ""
					};
					oTable.getBinding("items").refresh(true);
				},

				DeleteStepInUrlParam: function() {
					var oURLModelEdit = new sap.ui.model.json.JSONModel({
						"activity": ""
					});
					var oActivityListEditTable = sap.ui.getCore().byId("activityListEditTable2");
					var selectedRows = oActivityListEditTable.getSelectedContexts();
					var a = selectedRows[0].sPath;
					var b = a.substring(a.lastIndexOf("/") + 1);
					var itemArray = oActivityListEditTable.getModel().getData().Info;
					for (var selectedRow = selectedRows.length - 1; selectedRow >= 0; selectedRow--) {
						itemArray.splice(b, 1);
					}
					oURLModelEdit.setData({
						activity: itemArray
					});
					oActivityListEditTable.getBinding("items").refresh(true);
				},

				UrlParamHandleOk: function() {
					var that = this;
					that._oUrlParamDialog.close();
					var oTable = sap.ui.getCore().byId("activityListEditTable2");
					var Tabledata = oTable.getModel().getData().Info;
					var oTestCaseCreationModel = sap.ui.getCore().getModel("tcCreateModel");
					var urlParamStr = "";
					for (var i = 0; i < Tabledata.length; i++) {
						urlParamStr = urlParamStr + Tabledata[i].TestplanName + "=" + Tabledata[i].urlvalue + "&";
					}
					urlParamStr = urlParamStr.replace(/&$/, '');
					oTestCaseCreationModel.setProperty("/urlParam", urlParamStr);
					this._oStepData = Tabledata;
				}*/
	});
});