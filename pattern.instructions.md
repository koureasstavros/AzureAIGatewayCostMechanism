Instructions for AI Gateway Policy Code

APIS
Under the api folder there are all available APIs types in each folder.
Under the api folder, each subfolder corresponds to a specific API type, containing relevant files and definitions for that API.

INFORMATION APIS
-For the information APIs make sure that they contain rule set per mode and type
-- all model / deployment (mode) information based on the resource call should stay on the resource block using when condition for models or deployments and the resource call for the deployment information.
-- all harness tranformation (type) information based on related type should stay within the type-harness block using when condition for the type and the harness call for the transformation information.
--do not use when / otherwise conditions within another when / otherwise for mode and type, instead use the resource (when / otherwise) at first to get the information needeed and/or harness (when / otherwise) at later to transform the information needed for the related type or mode.

FRAGMENTS
Under the fragments folder, there are reusable policy fragments that can be used across different queries and mutations. Each fragment is defined in its own file, making it easy to import and use in various parts of the application.
-Do not use fragments for policy code that is only used in one place. Fragments should be used for code that is reused in multiple places to promote consistency and reduce duplication.
-Do not use fragments for policy processing code instead use it to keep values consistent across different queries and mutations. Fragments should not contain any logic or processing code, only the structure and fields of the data being queried or mutated.

INFORMATION FRAGMENTS
-Use common fragments like the deployments-* without conditional load into API policies as they are used in multiple places and promote consistency.

GENERAL GUIDELINES
-Do not use hardcoded values within policy code. Instead, use fragments to keep values consistent across different queries and mutations. This promotes maintainability and reduces the risk of errors due to hardcoded values.
-When there are sensitive values keep them into all-deployments-secretObjects fragment for example:
<set-variable name="subscriptionId" value="<subscription-id>" />
<set-variable name="resourceGroupName" value="<resource-group>" />
<set-variable name="foundryName" value="<foundry-name>" />
-Policies should have the proper syntax to avoid Error in element 'set-variable': 'Formatting' is an ambiguous reference between 'Newtonsoft.Json.Formatting' and 'System.Xml.Formatting'