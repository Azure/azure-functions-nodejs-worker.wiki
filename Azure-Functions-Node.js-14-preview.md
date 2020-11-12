> Note: Node.js 14 support for Azure Functions is currently being rolled out. If you do not see the option in your client tooling or Azure portal, check again soon.

While Node.js 14 support for Azure Functions is in preview, please keep in mind the following.

* When running locally, use [Azure Functions Core Tools](https://github.com/Azure/azure-functions-core-tools) 3.0.2996 or higher.
* To create an app in Azure, use the Azure portal or VS Code. Other deployment options will be added shortly.
* Not all platform optimizations have been enabled for Node.js 14. You may experience slightly longer cold start.
* Until Node.js 14 LTS is fully rolled out, your app might run on a slightly older version (14.11).
* We are looking into supporting ECMAScript modules. [#344](https://github.com/Azure/azure-functions-nodejs-worker/issues/344)

