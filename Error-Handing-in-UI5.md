/*global Map */
sap.ui.define([
	"sap/ui/model/Filter",
	"sap/ui/model/SimpleType",
	"sap/ui/model/ValidateException",
	"startv2appli/model/formatter"
], function(Filter, SimpleType,
	ValidateException, formatter) {
	"use strict";
	var oPackageField;
	return {
		/**
		 * Helper method to determine if a string is base 64 encoded or not
		 * @param {string} sQuery - String to check
		 * @returns {boolean} true if properly encoded to base 64, false otherwise
		 * @author I323538
		 * */
		formatter: formatter,
		isBase64Encoded: function(sQuery) {
			try {
				return btoa(atob(sQuery)) === sQuery;
			} catch (err) {
				return false;
			}
		},

		/**
		 * Removes selected steps from the table. Marks the flag as 'D' in case a custom code step is deleted
		 * @param {sap.m.Table} oEditTable - The table to remove the steps from
		 * @param {Map} mCustomCodeMap - The custom code map. 
		 * @param {sap.ui.core.mvc.Controller} detailViewController Reference to Detail Controller
		 * @param {sap.ui.core.mvc.Controller} saveTestCaseViewController Reference to SaveTestCase Controller
		 * @author I323538
		 * */

		removeSteps: function(oEditTable, mCustomCodeMap, detailViewController, saveTestCaseViewController) {
			var aSelectedRows;
			var oActivityModel;
			var aStepsArray;
			var oCustomCode = {};
			try {
				if (!mCustomCodeMap) {
					mCustomCodeMap = new Map();
				}
				oActivityModel = oEditTable.getModel("activityListModelEdit");
				aStepsArray = oActivityModel.getProperty("/activity");
				aSelectedRows = oEditTable.getSelectedContexts();
				if (aSelectedRows.length < 1) {
					sap.m.MessageBox.alert("Please select at least one row to delete", {
						title: "Invalid Selection"
					});
					return;
				}
				if (aStepsArray.length === 1) {
					sap.m.MessageBox.alert("The test case has only one step. Hence, the deletion is not possible as the test case cannot be blank.", {
						title: "Delete Steps"
					});
					// oEditTable.removeSelections();
					return;
				}
				if (aSelectedRows.length === aStepsArray.length) {
					sap.m.MessageBox.confirm(
						"The first step will be retained and all the other steps will be deleted as a test case cannot be blank. Are you sure you want to continue?", {
							title: "Delete Steps",
							onClose: function(oAction) {
								if (oAction === sap.m.MessageBox.Action.OK) {
									for (var iSelectedRow = aSelectedRows.length - 1; iSelectedRow > 0; iSelectedRow--) {
										var iStepNo = parseInt(aSelectedRows[iSelectedRow].getProperty("Step_No"), 10);
										if (aStepsArray[iStepNo - 1].stepType === "USER_EXIT") {
											// Custom code step
											// Remove from custom code array
											oCustomCode = mCustomCodeMap.get(aStepsArray[iStepNo - 1].name);
											oCustomCode.Flag = "D";
											oCustomCode.modified = true;
											/*jQuery.each(aCustomCodeArray, function(iArrIndex, oCustomCode) {
												if (oCustomCode.StepNo + 1 === aStepsArray[iStepNo - 1].Step_No) {
													oCustomCode.Flag = "D";
													oCustomCode.modified = true;
												}
											});*/
										}
										aStepsArray.splice(iStepNo - 1, 1);
									}

									jQuery.each(aStepsArray, function(iIndex, oStep) {
										oStep.Step_No = iIndex + 1;
										if (oStep.stepType === "USER_EXIT") {
											oCustomCode = mCustomCodeMap.get(oStep.name);
											if (oCustomCode.StepNo + 1 !== oStep.Step_No) {
												// Custom code's step number has been changed.
												// Mark this custom code as modified
												// Change the step number of custom code
												oCustomCode.StepNo = oStep.Step_No - 1;
												oCustomCode.modified = true;
											}
										}
									});
									oActivityModel.setProperty("/activity", aStepsArray);
									if (detailViewController) {
										// Update table title with actions count
										detailViewController.updateActionsCount(aStepsArray.length);
									}
									if (saveTestCaseViewController) {
										// Update table title with actions count
										saveTestCaseViewController.updateActionsCount(aStepsArray.length);
									}

									oEditTable.removeSelections();
								}
								// else {
								// 	oEditTable.removeSelections();
								// }
							}
						});
					return;
				}

				sap.m.MessageBox.confirm("Are you sure you want to delete the selected step(s)?", {
					title: "Delete Steps",
					onClose: function(oAction) {
						if (oAction === sap.m.MessageBox.Action.OK) {
							for (var iSelectedRow = aSelectedRows.length - 1; iSelectedRow >= 0; iSelectedRow--) {
								var iStepNo = parseInt(aSelectedRows[iSelectedRow].getProperty("Step_No"), 10);
								if (aStepsArray[iStepNo - 1].stepType === "USER_EXIT") {
									// Custom code step
									// Remove from custom code array
									oCustomCode = mCustomCodeMap.get(aStepsArray[iStepNo - 1].name);
									oCustomCode.Flag = "D";
									oCustomCode.modified = true;
									/*jQuery.each(aCustomCodeArray, function(iArrIndex, oCustomCode) {
										if (oCustomCode.StepNo + 1 === aStepsArray[iStepNo - 1].Step_No) {
											oCustomCode.Flag = "D";
											oCustomCode.modified = true;
										}
									});*/
								}
								aStepsArray.splice(iStepNo - 1, 1);
							}

							jQuery.each(aStepsArray, function(iIndex, oStep) {
								oStep.Step_No = iIndex + 1;
								if (oStep.stepType === "USER_EXIT") {
									oCustomCode = mCustomCodeMap.get(oStep.name);
									if (oCustomCode.StepNo + 1 !== oStep.Step_No) {
										// Custom code's step number has been changed.
										// Mark this custom code as modified
										// Change the step number of custom code
										oCustomCode.StepNo = oStep.Step_No - 1;
										oCustomCode.modified = true;
									}
								}
							});
							oActivityModel.setProperty("/activity", aStepsArray);
							if (detailViewController) {
								// Update table title with actions count
								detailViewController.updateActionsCount(aStepsArray.length);
							}
							if (saveTestCaseViewController) {
								// Update table title with actions count
								saveTestCaseViewController.updateActionsCount(aStepsArray.length);
							}
							oEditTable.removeSelections();
						}
						// else {
						// 	oEditTable.removeSelections();
						// }
					}
				});
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},
		/**
		 * Parses the Error message returned from server. Currently implemented for standard oData error messages that are JSON or XML
		 * @param {Object} oError - The error object returned in oData service call
		 * @returns {string} The error message
		 * @author I323538
		 * */

		getErrorMessage: function(oError) {
			var sErrorMessage = "";
			var sResponseText;
			var oResponse;
			try {
				sResponseText = oError.responseText;
				if (this.isJSON(sResponseText)) {
					oResponse = JSON.parse(sResponseText);
					sErrorMessage = oResponse.error.message.value;
				} else if (this.isXML(sResponseText)) {
					oResponse = $.parseXML(sResponseText);
					var oErrorNode = oResponse.getElementsByTagName("message")[0];
					if (oErrorNode) {
						sErrorMessage = oErrorNode.childNodes[0].nodeValue;
					}
				} else if (typeof sResponseText === "string") {
					sErrorMessage = sResponseText;
				}
			} catch (e) {
				sErrorMessage = e.message;
			}
			return sErrorMessage;
		},
		replaceAll: function(str, find, replace) {
			return str.replace(new RegExp(this.escapeRegExp(find), 'g'), replace);
		},
		escapeRegExp: function(str) {
			return str.replace(/([.*+?^=!:${}()|\[\]\/\\])/g, "\\$1");
		},
		deleteEditLock: function(ownerComponent, testCaseId) {
			var editLockUrl = "/LockSet(TestcaseId='" + testCaseId + "')";
			ownerComponent.getModel().remove(editLockUrl, {
				success: function(oData, oResponse) {
					jQuery.sap.log.info("Edit Lock deleted successfuly");
				},
				error: function(oError) {
					jQuery.sap.log.error("An exception occurred while deleting the edit lock");
				}
			});
		},
		getCustomCodeJSONNode: function(oCustomCodeObject) {
			var iStepNo;
			var sMethodID, sMethodLabel;
			var oCustomCodeNode = {};
			if (!oCustomCodeObject) {
				return oCustomCodeNode;
			}
			if (!oCustomCodeObject.methodID) {
				sMethodID = "";
			} else {
				sMethodID = oCustomCodeObject.methodID;
			}
			sMethodLabel = oCustomCodeObject.methodName;
			try {
				iStepNo = oCustomCodeObject.StepNo;
				oCustomCodeNode.stepDisplayType = "Custom Code";
				oCustomCodeNode.Step_No = iStepNo + 1;
				oCustomCodeNode.Step_Description = "";
				oCustomCodeNode.name = sMethodID;
				oCustomCodeNode.nearby = "";
				oCustomCodeNode.value = "";
				oCustomCodeNode.optionalStep = "";
				oCustomCodeNode.importParameter = "";
				oCustomCodeNode.timestamp = "";
				oCustomCodeNode.toggleFeature = "";
				oCustomCodeNode.comment = "";
				oCustomCodeNode.toggleState = "";
				oCustomCodeNode.UICheck = "";
				oCustomCodeNode.exportParameter = "";
				oCustomCodeNode.ID = sMethodID;
				oCustomCodeNode.label = "USER-EXIT: " + sMethodLabel;
				oCustomCodeNode.stepType = "USER_EXIT";
				oCustomCodeNode.perfOn = "";
				oCustomCodeNode.formula = "";
				oCustomCodeNode.objectRepository = "";
				oCustomCodeNode.nodeKey = "";
				oCustomCodeNode.action = "FIELD";
				oCustomCodeNode.check = "";
				oCustomCodeNode.checkParameter = "";
				oCustomCodeNode.formulaName = "";
				oCustomCodeNode.changeable = "";
				oCustomCodeNode.isInSAP = false;
				oCustomCodeNode.isTable = false;
				oCustomCodeNode.UITech = "";
				oCustomCodeNode.techObj = "";
				oCustomCodeNode.serviceName = "";
				oCustomCodeNode.entitySetName = "";
				oCustomCodeNode.property1 = "";
				oCustomCodeNode.property2 = "";
				oCustomCodeNode.property3 = "";
				oCustomCodeNode.filter1 = "";
				oCustomCodeNode.filter2 = "";
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
			return oCustomCodeNode;
		},
		/*getLoginFailureJSONNode: function() {
			var oJsonNode = {};
			try {
				oJsonNode.exportParameter = "";
				oJsonNode.importParameter = "";
				oJsonNode.label = "";
				oJsonNode.reason = "Login Failure";
				oJsonNode.status = "Failed";
				oJsonNode.stepNo = "0";
				oJsonNode.timeForExecution = "-";
				oJsonNode.type = "APP_ERR";
				oJsonNode.value = "";
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
			return oJsonNode;
		},*/
		getFailedNode: function(sReason) {
			var oJsonNode = {};
			try {
				oJsonNode.exportParameter = "";
				oJsonNode.importParameter = "";
				oJsonNode.label = "";
				oJsonNode.reason = sReason;
				oJsonNode.status = "Failed";
				oJsonNode.stepNo = "0";
				oJsonNode.timeForExecution = "-";
				oJsonNode.type = "APP_ERR";
				oJsonNode.value = "";
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
			return oJsonNode;
		},
		getCustomCodeSteps: function(aStepsArray) {
			var aCustomCodeSteps = [];
			if (!aStepsArray) {
				return [];
			}
			jQuery.each(aStepsArray, function(iIndex, oStep) {
				if (oStep.stepType === "USER_EXIT") {
					aCustomCodeSteps.push(oStep);
				}
			});
			return aCustomCodeSteps;
		},
		/**
		 * {JSDoc}
		 *
		 * The splice() method changes the content of a string by removing a range of
		 * characters and/or adding new characters.
		 *
		 * @param {String} sOriginalString original String
		 * @param {number} iStart Index at which to start changing the string.
		 * @param {number} iDeleteCount An integer indicating the number of old chars to remove.
		 * @param {string} sStringToInsert The String that is spliced in.
		 * @return {string} A new string with the spliced substring.
		 */
		insertSubstring: function(sOriginalString, iStart, iDeleteCount, sStringToInsert) {
			return sOriginalString.slice(0, iStart) + sStringToInsert + sOriginalString.slice(iStart + Math.abs(iDeleteCount));
		},
		/**
		 * Checks whether the passed string is a valid XML or not
		 * @param {String} sTestString The string to test
		 * @return {Boolean} True if valid XML False otherwise
		 * @author I323538
		 */
		isXML: function(sTestString) {
			try {
				$.parseXML(sTestString); //is valid XML
				return true;
			} catch (err) {
				// was not XML
				return false;
			}
		},
		isJSON: function(sTestString) {
			try {
				$.parseJSON(sTestString); //is valid JSON
				return true;
			} catch (err) {
				// was not JSON
				return false;
			}
		},
		isEmptyObject: function(obj) {
			for (var key in obj) {
				if (obj.hasOwnProperty(key)) {
					return false;
				}
			}
			return true;
		},
		returnEmptyIfNull: function(sTestString) {
			if (sTestString) {
				return sTestString;
			}
			return "";
		},
		/**
		 * Opens a value help dialog for selection of ABAP package
		 * @param {sap.ui.base.Event} oEvent The Event which triggered the function
		 * @author I323538
		 */
		onPackageValueHelp: function(oEvent) {
			var oSource = oEvent.getSource();
			oPackageField = oSource;
			if (!this.packageValueHelpDialog) {
				this.packageValueHelpDialog = sap.ui.xmlfragment("startv2appli.fragment.PackageValueHelp", this);
				this.getView().addDependent(this.packageValueHelpDialog);
			}
			this.packageValueHelpDialog.open();
		},
		/**
		 * Triggers a search for package based on the value of the search field
		 * @param {sap.ui.base.Event} oEvent The Event which triggered the search - typically a click on search button
		 * @author I323538
		 */
		onPackageSearch: function(oEvent) {
			// Should be appended with '%' as per ABAP design.
			// '%' acts as a wildcard character to enable 'Contains' check
			var sValue = oEvent.getParameter("value") + "%";
			var oFilter = new Filter("DEVCLASS", sap.ui.model.FilterOperator.EQ, sValue);
			var oBinding = oEvent.getSource().getBinding("items");
			oBinding.filter([oFilter]);
		},
		/**
		 * Closes the value help dialog and populates the input field for the package with the selected value
		 * @param {sap.ui.base.Event} oEvent The Event which triggered the function
		 * @author I323538
		 */
		handlePackageClose: function(oEvent) {
			var oSelectedContexts = oEvent.getParameter("selectedContexts");
			if (oSelectedContexts.length) {
				var sPackage = oSelectedContexts.map(function(oContext) {
					return oContext.getProperty("DEVCLASS");
				})[0];
				if (oPackageField) {
					oPackageField.setValue(sPackage);
				}
			}
			oEvent.getSource().getBinding("items").filter([]);
		},
		setImpExpToUpperCase: function(steps) {
			for (var i = 0; i < steps.length; i++) {
				steps[i].importParameter = steps[i].importParameter.toUpperCase();
				steps[i].exportParameter = steps[i].exportParameter.toUpperCase();
				steps[i].checkParameter = steps[i].checkParameter.toUpperCase();
			}
			return steps;
		},
		isLengthOfImpExpValid: function(StepsArray) {
			if (StepsArray) {
				for (var i = 0; i < StepsArray.length; i++) {
					if (StepsArray[i].exportParameter && StepsArray[i].exportParameter.length > 30) {
						return false;
					}
					if (StepsArray[i].importParameter && StepsArray[i].importParameter.length > 30) {
						return false;
					}
				}
			}
			return true;
		},

		checkForDuplicateExport: function(StepsArray) {
			if (StepsArray) {
				var exportArray = [];
				for (var i = 0; i < StepsArray.length; i++) {
					if (StepsArray[i].exportParameter) {
						if (exportArray.indexOf(StepsArray[i].exportParameter) !== -1) {
							return true;
						} else {
							exportArray.push(StepsArray[i].exportParameter);
						}
					}
				}
			}
			return false;
		},

		checkForInvalidImport: function(StepsArray) {
			if (StepsArray) {
				var importArray = [];
				for (var i = 0; i < StepsArray.length; i++) {
					if (StepsArray[i].importParameter) {

						/*	if (StepsArray[i].importParameter.includes("<") || StepsArray[i].importParameter.includes(">") || StepsArray[i].importParameter.includes(
									"\"") || StepsArray[i].importParameter.includes("\'") || StepsArray[i].importParameter.includes("&")) {*/
						if (StepsArray[i].importParameter.match(/(\W+)/)) {
							return {status:true, stepno:i + 1};

						} else {
							importArray.push(StepsArray[i].importParameter);
						}
					}
				}
			}
			return {status:false};
		},

		checkForInvalidExport: function(StepsArray) {
			if (StepsArray) {
				var exportArray = [];
				for (var i = 0; i < StepsArray.length; i++) {
					if (StepsArray[i].exportParameter) {

						/*if (StepsArray[i].exportParameter.includes("<") || StepsArray[i].exportParameter.includes(">") || StepsArray[i].exportParameter.includes(
								"\"") || StepsArray[i].exportParameter.includes("\'") || StepsArray[i].exportParameter.includes("&")) {*/
						if (StepsArray[i].exportParameter.match(/(\W+)/)) {
							return {status:true, stepno:i + 1};

						} else {
							exportArray.push(StepsArray[i].exportParameter);
						}
					}
				}
			}
			return {status:false};
		},

		checkForInvalidComment: function(StepsArray) {
			if (StepsArray) {
				var commentArray = [];
				for (var i = 0; i < StepsArray.length; i++) {
					if (StepsArray[i].comment) {

						if (StepsArray[i].comment.includes("\"")) {
							return {status:true, stepno:i + 1};
						} else {
							commentArray.push(StepsArray[i].comment);
						}
					}
				}
			}
			return {status:false};
		},

		handleFormulaSearchHelp: function(oEvent) {
			this._actionTableValueField = oEvent.getSource();
			if (!this._oFormulaValueHelp) {
				this._oFormulaValueHelp = sap.ui.xmlfragment("STARTVariablesDialog", "startv2appli.fragment.STARTVariablesDialog",
					this);
				this.getView().addDependent(this._oFormulaValueHelp);
			}
			if (oEvent.getSource().data("myData") === "formula") {
				// Formula column
				this._oFormulaValueHelp.setModel(this.getView().getModel("startVariablesModel"));
			} else {
				// Value column
				this._oFormulaValueHelp.setModel(this.getView().getModel("valueFormulasModel"));
			}
			// toggle compact style
			jQuery.sap.syncStyleClass("sapUiSizeCompact", this.getView(), this._oFormulaValueHelp);
			this._oFormulaValueHelp.open();
		},

		handleStartVariableSearch: function(oEvent) {
			var sValue = oEvent.getParameter("value");
			var oFilter = new sap.ui.model.Filter("Name", sap.ui.model.FilterOperator.Contains, sValue);
			var oBinding = oEvent.getSource().getBinding("items");
			oBinding.filter([oFilter]);
		},

		handleStartVariableConfirm: function(oEvent) {
			var formula = oEvent.getParameter("selectedItem").getProperty("title");
			var concatenatedValue = formula;
			if(this._actionTableValueField.getValue()){
				concatenatedValue = this._actionTableValueField.getValue() + ";" + formula;
			}
			
			this._actionTableValueField.setValue(concatenatedValue);
		},

		handleStartVariableClose: function(oEvent) {
			oEvent.getSource().getBinding("items").filter([]);
		},

		/**
		 * Validates formula field on change for all user actions using regex and invalidates the input field in case of an error
		 * @param {String} sValue - The formula entered in the formula field
		 * @returns - Nothing
		 * @author I303400
		 * */
		checkSystemVariable: SimpleType.extend("formula", {
			formatValue: function(sValue) {
				return sValue;
			},
			parseValue: function(sValue) {
				//parsing step takes place before validating step, value could be altered here
				return sValue;
			},
			validateValue: function(sValue) {
				var incorrectFormulaSyntax = "Incorrect syntax of formula";
				// Start Validation only if none of the conditions satisfy
				// Only numbers : ^\d+$
				// Nothing : ^$
				// one or more white spaces : ^\s+$
				if (!sValue.match(/(^\d+$|^$|^\s+$|^[a-zA-Z ]+$)/)) {
					var splitValue =sValue.split(";");
					for(var i=0;i<splitValue.length;i++){
					if (!splitValue[i].match(
							/(\$CHECK\[.*\]|\$SORT\[ASC\s*\]|\$SORT\[DESC\s*\]|^\$SORT$|\$CLOSEWIN|\$CLOSETAB\[.*\]|\$SWITCHTAB\[.*\]|\$SWITCHTAB|\$REG\[.*\]|\$YEARSTART\[.*\]|\$YEAREND\[.*\]|\$YEAR\[.*\]|\$MONTH\[.*\]|\$DAY\[.*\]|\$WEEKDAY\[.*\]|\$EXTRACT\[.*\]|\$NOW|\$TIMESTAMP|\$REFRESH|\$BLUR|\$PREVSTEPSTATUS|\$CURRSTEPVALUE|\$EXP\[.*\]|\$SCROLL\[(UP\s*,\s*[1-9]{1}[0-9]{0,1}\s*|UP)\]|\$SCROLL\[(DOWN\s*,\s*[1-9]{1}[0-9]{0,1}\s*|DOWN)\]|\$TODAY\[([+,-]\d+\s#[^x].+|#[^x].+)\]|\$FIRSTDATE\[([+,-]\d+\s#[^x].+|#[^x].+)\]|\$LASTDATE\[([+,-]\d+\s#[^x].+|#[^x].+)\]|\$RANDOM\[\s*\d+\s*-\s*\d+\s*\]|\$LISTINDEX\[\s*\d+\s*\]|\$TIMEOUT\[\s*\d+\s*\]|\$ROW\[\s*([1-999]+|LAST)\s*\]|\$PICKLABEL\[\s*[0-9a-zA-Z]+\s*\]|\$REPLACEWITH\[\s*[0-9a-zA-Z_]+\s*\]|\$WAIT\[\s*\d+\s*\]|\$REPEAT\[\s*\d+\s*,\s*\d+\s*\]|\$GLOBALWAIT\[\s*\d+\s*\]|(\$ALPHARAND|\$ALPHARAND\[(\s*\d+\s*|\s*)\])|\$WAITUNTIL\[\s*.*\s*,\s*.*\s*,\s*.*,\s*\d+\s*\]|\$(BEFORE|AFTER)\[\s*(id|label|xpath)\s*,\s*[^,]+\s*(,\s*\d+\s*\]|\])|\$REPEATUNTIL\[\s*(id|label|xpath)\s*,\s*.*\s*,\s*(visible|invisible|clickable)\s*,\s*\d+\s*,\s*.*\s*\]|\$REPEATUNTIL\[\s*(id|label|xpath)\s*,\s*.*\s*,\s*(visible|invisible|clickable)\s*,\s*\d+\s*,\s*.*\s*,\s*.*\s*\]|\$SKIP\[\s*.*\s*,\s*\d+\s*\])/
						)) {
						throw new ValidateException(incorrectFormulaSyntax + " " + splitValue[i]);

					}}
				}
			}
		}),

		displayKeyColumn: function(stepNo, detailController, saveTestcaseController, oTable, oViewModel) {
			var sStepNo;
			var iStepNo;
			var iRowNo;
			var bEditMode;
			var oActivityModel;
			var oKeyColumnModel;
			var oStepData;
			var aStepColumns;
			var aStepsArray;
			var oKeyColumnData;
			try {
				this.oViewModel = oViewModel;
				this.oTable = oTable;
				sStepNo = stepNo;
				iStepNo = parseInt(sStepNo, 10) - 1;
				oKeyColumnModel = new sap.ui.model.json.JSONModel();
				if (detailController) {
					bEditMode = oViewModel.getProperty("/mode") === "edit" ? true : false;
					if (bEditMode) {
						oActivityModel = oTable.getModel("activityListModelEdit");
					} else {
						oActivityModel = oTable.getModel("activityListModel");
					}
				} else if (saveTestcaseController) {
					oActivityModel = oTable.getModel("activityListModelEdit");
					oViewModel.setProperty("/mode", "edit");
				}

				// Take a deep copy
				aStepsArray = jQuery.extend(true, [], oActivityModel.getProperty("/activity"));
				oStepData = aStepsArray[iStepNo];
				iRowNo = parseInt(oStepData.rowNumber, 10);
				aStepColumns = oStepData.columns;
				//to ensure that the import and export parameter maintained in step level is reflected when key column popup is opened
				for (var i = 0; i < aStepColumns.length; i++) {
					if (aStepColumns[i].changeable.toUpperCase() === "TRUE") {
						aStepColumns[i].importParam = oStepData.importParameter;
						aStepColumns[i].exportParam = oStepData.exportParameter;
					}
				}
				oKeyColumnData = {
					stepNo: sStepNo,
					rowNo: iRowNo,
					keyColumns: aStepColumns,
					keyColumnState: "None"
				};
				oKeyColumnModel.setData(oKeyColumnData);
				if (!this.oKeyColumnDialog) {
					this.oKeyColumnDialog = sap.ui.xmlfragment("startv2appli.fragment.KeyColumn", this);
				}
				this.oKeyColumnDialog.setModel(oKeyColumnModel, "keyColumn");
				this.oKeyColumnDialog.setModel(oViewModel, "detailView");
				// Required for i18n
				if (detailController) {
					detailController.getView().addDependent(this.oKeyColumnDialog);
				} else if (saveTestcaseController) {
					saveTestcaseController.getView().addDependent(this.oKeyColumnDialog);
				}
				this.oKeyColumnDialog.open();
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}

		},

		onKeyColumnDialogConfirm: function(oEvent) {
			var sStepNo;
			var iStepNo;
			var iRowNo;
			var aStepColumns;
			var aStepsArray;
			var oKeyColumnModel;
			var oActivityModel;
			var oStepData;
			var bEditMode;
			try {
				// Return if the reference is null here
				if (this.oKeyColumnDialog) {
					oKeyColumnModel = this.oKeyColumnDialog.getModel("keyColumn");
				}
				bEditMode = this.oViewModel.getProperty("/mode") === "edit" ? true : false;
				// If not edit mode, just close the dialog without further processing
				if (!bEditMode) {
					this.onKeyColumnDialogCancel();
					return;
				}
				// Error Handling - if any of the references is null or undefined, exit immediately
				if (!(oKeyColumnModel || oKeyColumnModel.getProperty("/stepNo"))) {
					sap.m.MessageToast.show("Unable to maintain keycolumn. Please try later");
					this.onKeyColumnDialogCancel();
					return;
				}
				var rowNumberRegex = /^[\d]+$/gi;
				iRowNo = oKeyColumnModel.getProperty("/rowNo"); // Row number maintained by user
				var bValid = rowNumberRegex.test(iRowNo);
				if (iRowNo < 1 || !bValid) {
					oKeyColumnModel.setProperty("/keyColumnState", "Error");
					return;
				} else {
					oKeyColumnModel.setProperty("/keyColumnState", "None");
				}

				oActivityModel = this.oTable.getModel("activityListModelEdit"); // The steps that are in edit mode
				sStepNo = oKeyColumnModel.getProperty("/stepNo"); // Step on which the keycolumn was maintained
				iStepNo = parseInt(sStepNo, 10) - 1;
				aStepColumns = oKeyColumnModel.getProperty("/keyColumns"); // The keycolumns data
				aStepsArray = oActivityModel.getProperty("/activity"); // All the steps
				oStepData = aStepsArray[iStepNo]; // Get the required step
				oStepData.rowNumber = iRowNo + ""; // Conversion to string format
				oStepData.columns = aStepColumns; // The keycolumns that were edited
				//changing the import parameter from step level should get reflected in the key column as well
				for (var i = 0; i < aStepColumns.length; i++) {
					if (aStepColumns[i].changeable.toUpperCase() === "TRUE") {
						oStepData.importParameter = aStepColumns[i].importParam;
						oStepData.label = aStepColumns[i].label;
					}
				}
				aStepsArray[iStepNo] = oStepData;
				oActivityModel.setProperty("/activity", aStepsArray);
				this.onKeyColumnDialogCancel(); // Close the dialog
			} catch (e) {
				jQuery.sap.log.error(e.message);
			}
		},

		onKeyColumnDialogCancel: function(oEvent) {
			if (this.oKeyColumnDialog) {
				this.oKeyColumnDialog.destroy();
				this.oKeyColumnDialog = null;
			}
		},

		onKeyColumnSelect: function(oEvent) {
			var sPath = oEvent.getSource().getBindingContext("keyColumn").getPath();
			var iIndex = parseInt(sPath.substring(sPath.lastIndexOf("/") + 1), 10);
			var sCheckboxValue = oEvent.getParameter("selected");
			if (sCheckboxValue) {
				this.oKeyColumnDialog.getModel("keyColumn").getData().keyColumns[iIndex].key = "X";
			} else {
				this.oKeyColumnDialog.getModel("keyColumn").getData().keyColumns[iIndex].key = "";
			}
		}
	};
});