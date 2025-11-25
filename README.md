## ArcGIS ArcGIS items using OAuth 2.0

> **Attribution**: [Original source code from](https://developers.arcgis.com/javascript/latest/sample-code/identity-oauth-basic/)

This source code has been modified to work with any ArcGIS deployment (ArcGIS Enterprise, ArcGIS Online or ArcGIS Location Platform). The original sample code only uses OAuth 2.0 for authentication against ArcGIS Online.

This demo uses:
* [ArcGIS API for JavaScript](https://developers.arcgis.com/javascript/latest/) 4.34 (core and web components)
* [Calcite Web Components](https://developers.arcgis.com/calcite-design-system/)

### Configuration

1. Create a file named `config.js` in the root directory of the project (rename [config.js.tmpl](./config.js.tmpl)).
2. If you are using ArcGIS Enterprise, set the `portalUrl` property to the URL of your portal.
3. Set the `appId` property to the OAuth App ID you created in your ArcGIS Enterprise portal.
4. Set the `itemId` property with a web map item ID.
5. Save the file.

> **Note**: When creating the OAuth 2.0 developer credential, set the redirect URI to `http://localhost:5173/` or `http://localhost:5173/oauth-callback.html` (the URL where you will be hosting the demo).

### Running the demo

1. Open a terminal and navigate to the root directory of the project.
2. Run `npm install` to install the dependencies.
3. Run `npm start` to start a local development server.
4. Open your web browser and navigate to `http://localhost:5173/` to view the demo.