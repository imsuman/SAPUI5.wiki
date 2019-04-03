sap.ui.define([
	"startv2appli/controller/BaseController",
	"sap/ui/model/json/JSONModel"
	], function(BaseController, JSONModel) {
	"use strict";
	
	return BaseController.extend("startv2appli.controller.App", {
		onInit: function() {
			var oViewModel = new JSONModel({
				busy: true,
				delay: 0
			});
			this.oViewModel = oViewModel;
			this.getView().setModel(oViewModel, "appView");
			this.oEventBus = this.getEventBus();
			this.getOwnerComponent()._oSplitApp = this.getView().byId("idAppControl");
		}
	});
});