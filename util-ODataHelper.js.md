sap.ui.define([
	"jquery.sap.global"
], function(jQuery) {
	"use strict";

	return {
		callOData: function(oModel, sUrl, sMethod, oParameters, oPayload) {
			return new Promise(function(resolve, reject) {
				if (!(oModel && sUrl && sMethod)) {
					reject("Invalid parameters passed");
				}
				if (!oParameters) {
					oParameters = {};
				}
				switch (sMethod.toUpperCase()) {
					case "GET":
						oModel.read(sUrl, {
							async: true,
							filters: oParameters.filters,
							sorters: oParameters.sorters,
							success: function(oData, oResponse) {
								resolve(oData);
							},
							error: function(oError) {
								reject(oError);
							}
						});
						break;
					case "POST":
						oModel.create(sUrl, oPayload, {
							async: true,
							filters: oParameters.filters,
							sorters: oParameters.sorters,
							success: function(oData, oResponse) {
								resolve(oData);
							},
							error: function(oError) {
								reject(oError);
							}
						});
						break;
					case "PUT":
						oModel.update(sUrl, oPayload, {
							async: true,
							filters: oParameters.filters,
							sorters: oParameters.sorters,
							success: function(oData, oResponse) {
								resolve(oData);
							},
							error: function(oError) {
								reject(oError);
							}
						});
						break;
					case "DELETE":
						oModel.remove(sUrl, {
							async: true,
							filters: oParameters.filters,
							sorters: oParameters.sorters,
							success: function(oData, oResponse) {
								resolve(oData);
							},
							error: function(oError) {
								reject(oError);
							}
						});
						break;
					default:
						jQuery.sap.log.error("No case matched");
						break;
				}
			});
		}
	};
});