# RevEng.AI Python SDK

This is the Python SDK for the RevEng.AI API.

To use the SDK you will first need to obtain an API key from [https://reveng.ai](https://reveng.ai/register).

## Installation
Once you have the API key you can install the SDK via pip:
```bash
pip install revengai
```

## Usage

The following is an example of how to use the SDK to get the logs of an analysis:

```python
import os
import revengai

configuration = revengai.Configuration(api_key={'APIKey': os.environ["API_KEY"]})

# Enter a context with an instance of the API client
with revengai.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = revengai.AnalysesCoreApi(api_client)
    analysis_id = 715320

    try:
        # Gets the logs of an analysis
        api_response = api_instance.get_analysis_logs(analysis_id)
        print("The response of AnalysesCoreApi->get_analysis_logs:\n")
        print(api_response)
    except Exception as e:
        print("Exception when calling AnalysesCoreApi->get_analysis_logs: %s\n" % e)
```

## Documentation for API Endpoints

All URIs are relative to *https://api.reveng.ai*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AgentApi* | [**check_capabilities_task_status_v2_analyses_analysis_id_agent_capabilities_status_get**](docs/AgentApi.md#check_capabilities_task_status_v2_analyses_analysis_id_agent_capabilities_status_get) | **GET** /v2/analyses/{analysis_id}/agent/capabilities/status | Check the status of a capabilities analysis workflow
*AgentApi* | [**check_protocols_task_status_v2_analyses_analysis_id_agent_protocols_status_get**](docs/AgentApi.md#check_protocols_task_status_v2_analyses_analysis_id_agent_protocols_status_get) | **GET** /v2/analyses/{analysis_id}/agent/protocols/status | Check the status of a protocols discovery workflow
*AgentApi* | [**check_remediation_task_status_v2_analyses_analysis_id_agent_remediation_status_get**](docs/AgentApi.md#check_remediation_task_status_v2_analyses_analysis_id_agent_remediation_status_get) | **GET** /v2/analyses/{analysis_id}/agent/remediation/status | Check the status of a remediation analysis workflow
*AgentApi* | [**check_report_analysis_task_status_v2_analyses_analysis_id_agent_report_analysis_status_get**](docs/AgentApi.md#check_report_analysis_task_status_v2_analyses_analysis_id_agent_report_analysis_status_get) | **GET** /v2/analyses/{analysis_id}/agent/report-analysis/status | Check the status of a report analysis workflow
*AgentApi* | [**check_secrets_task_status_v2_analyses_analysis_id_agent_secrets_status_get**](docs/AgentApi.md#check_secrets_task_status_v2_analyses_analysis_id_agent_secrets_status_get) | **GET** /v2/analyses/{analysis_id}/agent/secrets/status | Check the status of a secrets discovery workflow
*AgentApi* | [**check_triage_task_status_v2_analyses_analysis_id_agent_triage_status_get**](docs/AgentApi.md#check_triage_task_status_v2_analyses_analysis_id_agent_triage_status_get) | **GET** /v2/analyses/{analysis_id}/agent/triage/status | Check the status of a triage analysis workflow
*AgentApi* | [**create_capabilities_task_v2_analyses_analysis_id_agent_capabilities_post**](docs/AgentApi.md#create_capabilities_task_v2_analyses_analysis_id_agent_capabilities_post) | **POST** /v2/analyses/{analysis_id}/agent/capabilities | Queues a capabilities analysis workflow process
*AgentApi* | [**create_protocols_task_v2_analyses_analysis_id_agent_protocols_post**](docs/AgentApi.md#create_protocols_task_v2_analyses_analysis_id_agent_protocols_post) | **POST** /v2/analyses/{analysis_id}/agent/protocols | Queues a protocols discovery workflow process
*AgentApi* | [**create_remediation_task_v2_analyses_analysis_id_agent_remediation_post**](docs/AgentApi.md#create_remediation_task_v2_analyses_analysis_id_agent_remediation_post) | **POST** /v2/analyses/{analysis_id}/agent/remediation | Queues a remediation analysis workflow process
*AgentApi* | [**create_report_analysis_task_v2_analyses_analysis_id_agent_report_analysis_post**](docs/AgentApi.md#create_report_analysis_task_v2_analyses_analysis_id_agent_report_analysis_post) | **POST** /v2/analyses/{analysis_id}/agent/report-analysis | Queues a combined report analysis workflow process
*AgentApi* | [**create_secrets_task_v2_analyses_analysis_id_agent_secrets_post**](docs/AgentApi.md#create_secrets_task_v2_analyses_analysis_id_agent_secrets_post) | **POST** /v2/analyses/{analysis_id}/agent/secrets | Queues a secrets discovery workflow process
*AgentApi* | [**create_triage_task_v2_analyses_analysis_id_agent_triage_post**](docs/AgentApi.md#create_triage_task_v2_analyses_analysis_id_agent_triage_post) | **POST** /v2/analyses/{analysis_id}/agent/triage | Queues a triage analysis workflow process
*AgentApi* | [**get_capabilities_result_v2_analyses_analysis_id_agent_capabilities_get**](docs/AgentApi.md#get_capabilities_result_v2_analyses_analysis_id_agent_capabilities_get) | **GET** /v2/analyses/{analysis_id}/agent/capabilities | Get Capabilities Result
*AgentApi* | [**get_protocols_result_v2_analyses_analysis_id_agent_protocols_get**](docs/AgentApi.md#get_protocols_result_v2_analyses_analysis_id_agent_protocols_get) | **GET** /v2/analyses/{analysis_id}/agent/protocols | Get Protocols Result
*AgentApi* | [**get_remediation_result_v2_analyses_analysis_id_agent_remediation_get**](docs/AgentApi.md#get_remediation_result_v2_analyses_analysis_id_agent_remediation_get) | **GET** /v2/analyses/{analysis_id}/agent/remediation | Get Remediation Result
*AgentApi* | [**get_report_analysis_result_v2_analyses_analysis_id_agent_report_analysis_get**](docs/AgentApi.md#get_report_analysis_result_v2_analyses_analysis_id_agent_report_analysis_get) | **GET** /v2/analyses/{analysis_id}/agent/report-analysis | Get Report Analysis Result
*AgentApi* | [**get_secrets_result_v2_analyses_analysis_id_agent_secrets_get**](docs/AgentApi.md#get_secrets_result_v2_analyses_analysis_id_agent_secrets_get) | **GET** /v2/analyses/{analysis_id}/agent/secrets | Get Secrets Result
*AgentApi* | [**get_triage_result_v2_analyses_analysis_id_agent_triage_get**](docs/AgentApi.md#get_triage_result_v2_analyses_analysis_id_agent_triage_get) | **GET** /v2/analyses/{analysis_id}/agent/triage | Get Triage Result
*AgentApi* | [**v3_add_analysis_ioc**](docs/AgentApi.md#v3_add_analysis_ioc) | **POST** /v3/analyses/{analysis_id}/iocs | Add an indicator of compromise to an analysis.
*AgentApi* | [**v3_cancel_rename_unnamed_functions**](docs/AgentApi.md#v3_cancel_rename_unnamed_functions) | **POST** /v3/analyses/{analysis_id}/agents/rename-unnamed-functions/cancel | Cancel the rename-unnamed-functions agent.
*AgentApi* | [**v3_cancel_security_scan_operation**](docs/AgentApi.md#v3_cancel_security_scan_operation) | **POST** /v3/operations/security-scan/{analysis_id}:cancel | Cancel a security-scan operation.
*AgentApi* | [**v3_delete_analysis_ioc**](docs/AgentApi.md#v3_delete_analysis_ioc) | **DELETE** /v3/analyses/{analysis_id}/iocs/{ioc_id} | Delete a user-added indicator of compromise.
*AgentApi* | [**v3_get_binary_agent_feedback**](docs/AgentApi.md#v3_get_binary_agent_feedback) | **GET** /v3/analyses/{analysis_id}/agents/{agent}/feedback | Get the caller&#39;s feedback on an agent&#39;s output.
*AgentApi* | [**v3_get_capabilities_operation**](docs/AgentApi.md#v3_get_capabilities_operation) | **GET** /v3/operations/capabilities/{analysis_id} | Get a capabilities operation.
*AgentApi* | [**v3_get_crypto_explain_operation**](docs/AgentApi.md#v3_get_crypto_explain_operation) | **GET** /v3/operations/crypto-explain/{function_id} | Get a crypto-explain operation.
*AgentApi* | [**v3_get_crypto_scan_operation**](docs/AgentApi.md#v3_get_crypto_scan_operation) | **GET** /v3/operations/crypto-scan/{analysis_id} | Get a crypto-scan operation.
*AgentApi* | [**v3_get_cryptography_operation**](docs/AgentApi.md#v3_get_cryptography_operation) | **GET** /v3/operations/cryptography/{analysis_id} | Get a cryptography operation.
*AgentApi* | [**v3_get_execution_explain_operation**](docs/AgentApi.md#v3_get_execution_explain_operation) | **GET** /v3/operations/execution-explain/{function_id} | Get an execution-explain operation.
*AgentApi* | [**v3_get_execution_scan_operation**](docs/AgentApi.md#v3_get_execution_scan_operation) | **GET** /v3/operations/execution-scan/{analysis_id} | Get an execution-scan operation.
*AgentApi* | [**v3_get_fileio_operation**](docs/AgentApi.md#v3_get_fileio_operation) | **GET** /v3/operations/fileio/{analysis_id} | Get a fileio operation.
*AgentApi* | [**v3_get_filesystem_analyse_operation**](docs/AgentApi.md#v3_get_filesystem_analyse_operation) | **GET** /v3/operations/filesystem-analyse/{function_id} | Get a filesystem-analyse operation.
*AgentApi* | [**v3_get_filesystem_scan_operation**](docs/AgentApi.md#v3_get_filesystem_scan_operation) | **GET** /v3/operations/filesystem-scan/{analysis_id} | Get a filesystem-scan operation.
*AgentApi* | [**v3_get_networking_explain_operation**](docs/AgentApi.md#v3_get_networking_explain_operation) | **GET** /v3/operations/networking-explain/{function_id} | Get a networking-explain operation.
*AgentApi* | [**v3_get_networking_scan_operation**](docs/AgentApi.md#v3_get_networking_scan_operation) | **GET** /v3/operations/networking-scan/{analysis_id} | Get a networking-scan operation.
*AgentApi* | [**v3_get_protocols_operation**](docs/AgentApi.md#v3_get_protocols_operation) | **GET** /v3/operations/protocols/{analysis_id} | Get a protocols operation.
*AgentApi* | [**v3_get_remediation_operation**](docs/AgentApi.md#v3_get_remediation_operation) | **GET** /v3/operations/remediation/{analysis_id} | Get a remediation operation.
*AgentApi* | [**v3_get_rename_unnamed_functions_operation**](docs/AgentApi.md#v3_get_rename_unnamed_functions_operation) | **GET** /v3/operations/rename-unnamed-functions/{analysis_id} | Get a rename-unnamed-functions operation.
*AgentApi* | [**v3_get_rename_unnamed_functions_result**](docs/AgentApi.md#v3_get_rename_unnamed_functions_result) | **GET** /v3/analyses/{analysis_id}/agents/rename-unnamed-functions | Get rename-unnamed-functions agent result.
*AgentApi* | [**v3_get_rename_unnamed_functions_status**](docs/AgentApi.md#v3_get_rename_unnamed_functions_status) | **GET** /v3/analyses/{analysis_id}/agents/rename-unnamed-functions/status | Get rename-unnamed-functions agent status.
*AgentApi* | [**v3_get_report_analysis_operation**](docs/AgentApi.md#v3_get_report_analysis_operation) | **GET** /v3/operations/report-analysis/{analysis_id} | Get a report-analysis operation.
*AgentApi* | [**v3_get_secrets_operation**](docs/AgentApi.md#v3_get_secrets_operation) | **GET** /v3/operations/secrets/{analysis_id} | Get a secrets operation.
*AgentApi* | [**v3_get_security_scan_operation**](docs/AgentApi.md#v3_get_security_scan_operation) | **GET** /v3/operations/security-scan/{analysis_id} | Get a security-scan operation.
*AgentApi* | [**v3_get_triage_operation**](docs/AgentApi.md#v3_get_triage_operation) | **GET** /v3/operations/triage/{analysis_id} | Get a triage operation.
*AgentApi* | [**v3_list_analysis_iocs**](docs/AgentApi.md#v3_list_analysis_iocs) | **GET** /v3/analyses/{analysis_id}/iocs | List an analysis&#39;s indicators of compromise.
*AgentApi* | [**v3_list_operation_prerequisites**](docs/AgentApi.md#v3_list_operation_prerequisites) | **GET** /v3/operation-prerequisites | List operation prerequisites.
*AgentApi* | [**v3_run_capabilities**](docs/AgentApi.md#v3_run_capabilities) | **POST** /v3/analyses/{analysis_id}/capabilities:run | Run the capabilities agent.
*AgentApi* | [**v3_run_crypto_explain**](docs/AgentApi.md#v3_run_crypto_explain) | **POST** /v3/functions/{function_id}/crypto-explain:run | Run the crypto-explain agent.
*AgentApi* | [**v3_run_crypto_scan**](docs/AgentApi.md#v3_run_crypto_scan) | **POST** /v3/analyses/{analysis_id}/crypto-scan:run | Run the crypto-scan agent.
*AgentApi* | [**v3_run_cryptography**](docs/AgentApi.md#v3_run_cryptography) | **POST** /v3/analyses/{analysis_id}/cryptography:run | Run the cryptography agent.
*AgentApi* | [**v3_run_execution_explain**](docs/AgentApi.md#v3_run_execution_explain) | **POST** /v3/functions/{function_id}/execution-explain:run | Run the execution-explain agent.
*AgentApi* | [**v3_run_execution_scan**](docs/AgentApi.md#v3_run_execution_scan) | **POST** /v3/analyses/{analysis_id}/execution-scan:run | Run the execution-scan agent.
*AgentApi* | [**v3_run_fileio**](docs/AgentApi.md#v3_run_fileio) | **POST** /v3/analyses/{analysis_id}/fileio:run | Run the fileio agent.
*AgentApi* | [**v3_run_filesystem_analyse**](docs/AgentApi.md#v3_run_filesystem_analyse) | **POST** /v3/functions/{function_id}/filesystem-analyse:run | Run the filesystem-analyse agent.
*AgentApi* | [**v3_run_filesystem_scan**](docs/AgentApi.md#v3_run_filesystem_scan) | **POST** /v3/analyses/{analysis_id}/filesystem-scan:run | Run the filesystem-scan agent.
*AgentApi* | [**v3_run_networking_explain**](docs/AgentApi.md#v3_run_networking_explain) | **POST** /v3/functions/{function_id}/networking-explain:run | Run the networking-explain agent.
*AgentApi* | [**v3_run_networking_scan**](docs/AgentApi.md#v3_run_networking_scan) | **POST** /v3/analyses/{analysis_id}/networking-scan:run | Run the networking-scan agent.
*AgentApi* | [**v3_run_protocols**](docs/AgentApi.md#v3_run_protocols) | **POST** /v3/analyses/{analysis_id}/protocols:run | Run the protocols agent.
*AgentApi* | [**v3_run_remediation**](docs/AgentApi.md#v3_run_remediation) | **POST** /v3/analyses/{analysis_id}/remediation:run | Run the remediation agent.
*AgentApi* | [**v3_run_report_analysis**](docs/AgentApi.md#v3_run_report_analysis) | **POST** /v3/analyses/{analysis_id}/report-analysis:run | Run the report-analysis agent.
*AgentApi* | [**v3_run_secrets**](docs/AgentApi.md#v3_run_secrets) | **POST** /v3/analyses/{analysis_id}/secrets:run | Run the secrets agent.
*AgentApi* | [**v3_run_security_scan**](docs/AgentApi.md#v3_run_security_scan) | **POST** /v3/analyses/{analysis_id}/security-scan:run | Run the security-scan agent.
*AgentApi* | [**v3_run_triage**](docs/AgentApi.md#v3_run_triage) | **POST** /v3/analyses/{analysis_id}/triage:run | Run the triage agent.
*AgentApi* | [**v3_trigger_rename_unnamed_functions**](docs/AgentApi.md#v3_trigger_rename_unnamed_functions) | **POST** /v3/analyses/{analysis_id}/agents/rename-unnamed-functions | Run the rename-unnamed-functions agent.
*AgentApi* | [**v3_update_analysis_ioc**](docs/AgentApi.md#v3_update_analysis_ioc) | **PATCH** /v3/analyses/{analysis_id}/iocs/{ioc_id} | Edit a user-added indicator of compromise.
*AgentApi* | [**v3_upsert_binary_agent_feedback**](docs/AgentApi.md#v3_upsert_binary_agent_feedback) | **PUT** /v3/analyses/{analysis_id}/agents/{agent}/feedback | Record feedback on an agent&#39;s output.
*AnalysesBulkActionsApi* | [**bulk_add_analysis_tags**](docs/AnalysesBulkActionsApi.md#bulk_add_analysis_tags) | **PATCH** /v2/analyses/tags/add | Bulk Add Analysis Tags
*AnalysesBulkActionsApi* | [**bulk_delete_analyses**](docs/AnalysesBulkActionsApi.md#bulk_delete_analyses) | **PATCH** /v2/analyses/delete | Bulk Delete Analyses
*AnalysesBulkActionsApi* | [**v3_batch_add_analysis_tags**](docs/AnalysesBulkActionsApi.md#v3_batch_add_analysis_tags) | **POST** /v3/analyses:batchAddTags | Add tags to multiple analyses.
*AnalysesBulkActionsApi* | [**v3_batch_delete_analyses**](docs/AnalysesBulkActionsApi.md#v3_batch_delete_analyses) | **POST** /v3/analyses:batchDelete | Delete multiple analyses.
*AnalysesCommentsApi* | [**create_analysis_comment**](docs/AnalysesCommentsApi.md#create_analysis_comment) | **POST** /v2/analyses/{analysis_id}/comments | Create a comment for this analysis
*AnalysesCommentsApi* | [**delete_analysis_comment**](docs/AnalysesCommentsApi.md#delete_analysis_comment) | **DELETE** /v2/analyses/{analysis_id}/comments/{comment_id} | Delete a comment
*AnalysesCommentsApi* | [**get_analysis_comments**](docs/AnalysesCommentsApi.md#get_analysis_comments) | **GET** /v2/analyses/{analysis_id}/comments | Get comments for this analysis
*AnalysesCommentsApi* | [**update_analysis_comment**](docs/AnalysesCommentsApi.md#update_analysis_comment) | **PATCH** /v2/analyses/{analysis_id}/comments/{comment_id} | Update a comment
*AnalysesCoreApi* | [**add_user_string_to_analysis**](docs/AnalysesCoreApi.md#add_user_string_to_analysis) | **POST** /v3/analyses/{analysis_id}/user-provided-strings | Add a user-provided string to an analysis.
*AnalysesCoreApi* | [**create_analysis**](docs/AnalysesCoreApi.md#create_analysis) | **POST** /v2/analyses | Create Analysis
*AnalysesCoreApi* | [**delete_analysis**](docs/AnalysesCoreApi.md#delete_analysis) | **DELETE** /v2/analyses/{analysis_id} | Delete Analysis
*AnalysesCoreApi* | [**get_analysis_basic_info**](docs/AnalysesCoreApi.md#get_analysis_basic_info) | **GET** /v2/analyses/{analysis_id}/basic | Gets basic analysis information
*AnalysesCoreApi* | [**get_analysis_basic_info_0**](docs/AnalysesCoreApi.md#get_analysis_basic_info_0) | **GET** /v3/analyses/{analysis_id}/basic | Get basic analysis information
*AnalysesCoreApi* | [**get_analysis_bytes**](docs/AnalysesCoreApi.md#get_analysis_bytes) | **GET** /v3/analyses/{analysis_id}/bytes | Get the bytes of a binary
*AnalysesCoreApi* | [**get_analysis_function_map**](docs/AnalysesCoreApi.md#get_analysis_function_map) | **GET** /v2/analyses/{analysis_id}/func_maps | Get Analysis Function Map
*AnalysesCoreApi* | [**get_analysis_function_matches**](docs/AnalysesCoreApi.md#get_analysis_function_matches) | **GET** /v3/analyses/{analysis_id}/functions/matches | Get function-matching results for an analysis
*AnalysesCoreApi* | [**get_analysis_function_matching_status**](docs/AnalysesCoreApi.md#get_analysis_function_matching_status) | **GET** /v3/analyses/{analysis_id}/functions/matches/status | Get function-matching status for an analysis
*AnalysesCoreApi* | [**get_analysis_logs**](docs/AnalysesCoreApi.md#get_analysis_logs) | **GET** /v2/analyses/{analysis_id}/logs | Gets the logs of an analysis
*AnalysesCoreApi* | [**get_analysis_params**](docs/AnalysesCoreApi.md#get_analysis_params) | **GET** /v2/analyses/{analysis_id}/params | Gets analysis param information
*AnalysesCoreApi* | [**get_analysis_status**](docs/AnalysesCoreApi.md#get_analysis_status) | **GET** /v2/analyses/{analysis_id}/status | Gets the status of an analysis
*AnalysesCoreApi* | [**insert_analysis_log**](docs/AnalysesCoreApi.md#insert_analysis_log) | **POST** /v2/analyses/{analysis_id}/logs | Insert a log entry for an analysis
*AnalysesCoreApi* | [**list_analyses**](docs/AnalysesCoreApi.md#list_analyses) | **GET** /v2/analyses/list | Gets the most recent analyses
*AnalysesCoreApi* | [**lookup_binary_id**](docs/AnalysesCoreApi.md#lookup_binary_id) | **GET** /v2/analyses/lookup/{binary_id} | Gets the analysis ID from binary ID
*AnalysesCoreApi* | [**start_analysis_function_matching**](docs/AnalysesCoreApi.md#start_analysis_function_matching) | **POST** /v3/analyses/{analysis_id}/functions/matches | Start function matching for an analysis
*AnalysesCoreApi* | [**update_analysis**](docs/AnalysesCoreApi.md#update_analysis) | **PATCH** /v2/analyses/{analysis_id} | Update Analysis
*AnalysesCoreApi* | [**update_analysis_tags**](docs/AnalysesCoreApi.md#update_analysis_tags) | **PATCH** /v2/analyses/{analysis_id}/tags | Update Analysis Tags
*AnalysesCoreApi* | [**upload_file**](docs/AnalysesCoreApi.md#upload_file) | **POST** /v2/upload | Upload File
*AnalysesCoreApi* | [**v3_create_analysis**](docs/AnalysesCoreApi.md#v3_create_analysis) | **POST** /v3/analyses | Create an analysis
*AnalysesCoreApi* | [**v3_create_dynamic_execution_run**](docs/AnalysesCoreApi.md#v3_create_dynamic_execution_run) | **POST** /v3/analyses/{analysis_id}/dynamic-execution/runs | Start a dynamic execution run.
*AnalysesCoreApi* | [**v3_delete_analysis**](docs/AnalysesCoreApi.md#v3_delete_analysis) | **DELETE** /v3/analyses/{analysis_id} | Delete an analysis.
*AnalysesCoreApi* | [**v3_download_binary_export**](docs/AnalysesCoreApi.md#v3_download_binary_export) | **GET** /v3/analyses/{analysis_id}/binary-export | Download a binary export
*AnalysesCoreApi* | [**v3_get_analysis**](docs/AnalysesCoreApi.md#v3_get_analysis) | **GET** /v3/analyses/{analysis_id} | Get an analysis.
*AnalysesCoreApi* | [**v3_get_analysis_auto_unstrip_status**](docs/AnalysesCoreApi.md#v3_get_analysis_auto_unstrip_status) | **GET** /v3/analyses/{analysis_id}/auto-unstrip/status | Get the auto-unstrip status for an analysis.
*AnalysesCoreApi* | [**v3_get_analysis_functions_progress**](docs/AnalysesCoreApi.md#v3_get_analysis_functions_progress) | **GET** /v3/analyses/{analysis_id}/progress/functions | Get function embedding progress for an analysis.
*AnalysesCoreApi* | [**v3_get_analysis_global**](docs/AnalysesCoreApi.md#v3_get_analysis_global) | **GET** /v3/analyses/{analysis_id}/globals/{vaddr} | Get one global variable.
*AnalysesCoreApi* | [**v3_get_analysis_global_history**](docs/AnalysesCoreApi.md#v3_get_analysis_global_history) | **GET** /v3/analyses/{analysis_id}/globals/{vaddr}/history | List a global variable&#39;s versions.
*AnalysesCoreApi* | [**v3_get_analysis_logs**](docs/AnalysesCoreApi.md#v3_get_analysis_logs) | **GET** /v3/analyses/{analysis_id}/logs | Get the Analysis log
*AnalysesCoreApi* | [**v3_get_analysis_operation**](docs/AnalysesCoreApi.md#v3_get_analysis_operation) | **GET** /v3/operations/analyses/{analysis_id} | Get an Analysis-creation operation
*AnalysesCoreApi* | [**v3_get_analysis_strings**](docs/AnalysesCoreApi.md#v3_get_analysis_strings) | **GET** /v3/analyses/{analysis_id}/functions/strings | List strings for an analysis.
*AnalysesCoreApi* | [**v3_get_analysis_strings_status**](docs/AnalysesCoreApi.md#v3_get_analysis_strings_status) | **GET** /v3/analyses/{analysis_id}/functions/strings/status | Get the string-extraction status for an analysis.
*AnalysesCoreApi* | [**v3_get_binary_export_operation**](docs/AnalysesCoreApi.md#v3_get_binary_export_operation) | **GET** /v3/operations/binary-export/{task_id} | Get a binary export operation
*AnalysesCoreApi* | [**v3_get_dynamic_execution_operation**](docs/AnalysesCoreApi.md#v3_get_dynamic_execution_operation) | **GET** /v3/operations/dynamic-execution/{run_id} | Get a dynamic execution operation.
*AnalysesCoreApi* | [**v3_get_dynamic_execution_run**](docs/AnalysesCoreApi.md#v3_get_dynamic_execution_run) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id} | Get a dynamic execution run.
*AnalysesCoreApi* | [**v3_get_dynamic_execution_run_artifact**](docs/AnalysesCoreApi.md#v3_get_dynamic_execution_run_artifact) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/artifacts/{sha256} | Download a run&#39;s artifact.
*AnalysesCoreApi* | [**v3_get_dynamic_execution_run_logs_download**](docs/AnalysesCoreApi.md#v3_get_dynamic_execution_run_logs_download) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/logs/download | Download a run&#39;s execution logs archive.
*AnalysesCoreApi* | [**v3_get_dynamic_execution_run_memdump**](docs/AnalysesCoreApi.md#v3_get_dynamic_execution_run_memdump) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/memdumps/{sha256} | Download a run&#39;s memory dump.
*AnalysesCoreApi* | [**v3_get_dynamic_execution_run_pcap**](docs/AnalysesCoreApi.md#v3_get_dynamic_execution_run_pcap) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/pcap | Download a run&#39;s network capture.
*AnalysesCoreApi* | [**v3_get_dynamic_execution_run_report**](docs/AnalysesCoreApi.md#v3_get_dynamic_execution_run_report) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/report | Get a run&#39;s dynamic execution report.
*AnalysesCoreApi* | [**v3_get_dynamic_execution_run_screenshot**](docs/AnalysesCoreApi.md#v3_get_dynamic_execution_run_screenshot) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/screenshots/{index} | Download a run&#39;s screenshot.
*AnalysesCoreApi* | [**v3_get_dynamic_execution_run_summary**](docs/AnalysesCoreApi.md#v3_get_dynamic_execution_run_summary) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/summary | Get a run&#39;s dynamic execution summary.
*AnalysesCoreApi* | [**v3_get_dynamic_execution_run_wireshark_keys**](docs/AnalysesCoreApi.md#v3_get_dynamic_execution_run_wireshark_keys) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/wireshark-keys | Download a run&#39;s Wireshark TLS session keys.
*AnalysesCoreApi* | [**v3_get_dynamic_execution_summary_operation**](docs/AnalysesCoreApi.md#v3_get_dynamic_execution_summary_operation) | **GET** /v3/operations/dynamic-execution-summary/{run_id} | Get a dynamic execution summary operation.
*AnalysesCoreApi* | [**v3_grant_analysis_access**](docs/AnalysesCoreApi.md#v3_grant_analysis_access) | **POST** /v3/analyses/{analysis_id}/access-rules | Share an analysis with a user or team
*AnalysesCoreApi* | [**v3_list_analyses**](docs/AnalysesCoreApi.md#v3_list_analyses) | **GET** /v3/analyses | List analyses
*AnalysesCoreApi* | [**v3_list_analysis_access_rules**](docs/AnalysesCoreApi.md#v3_list_analysis_access_rules) | **GET** /v3/analyses/{analysis_id}/access-rules | List who an analysis is shared with
*AnalysesCoreApi* | [**v3_list_analysis_globals**](docs/AnalysesCoreApi.md#v3_list_analysis_globals) | **GET** /v3/analyses/{analysis_id}/globals | List the global variables in an analysis.
*AnalysesCoreApi* | [**v3_list_analysis_operations**](docs/AnalysesCoreApi.md#v3_list_analysis_operations) | **GET** /v3/analyses/{analysis_id}/operations | List the operations run on an analysis.
*AnalysesCoreApi* | [**v3_list_dynamic_execution_run_screenshots**](docs/AnalysesCoreApi.md#v3_list_dynamic_execution_run_screenshots) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/screenshots | List a run&#39;s screenshots.
*AnalysesCoreApi* | [**v3_list_dynamic_execution_runs**](docs/AnalysesCoreApi.md#v3_list_dynamic_execution_runs) | **GET** /v3/analyses/{analysis_id}/dynamic-execution/runs | List the dynamic execution runs.
*AnalysesCoreApi* | [**v3_list_example_analyses**](docs/AnalysesCoreApi.md#v3_list_example_analyses) | **GET** /v3/analyses/examples | List example analyses
*AnalysesCoreApi* | [**v3_list_global_functions**](docs/AnalysesCoreApi.md#v3_list_global_functions) | **GET** /v3/analyses/{analysis_id}/globals/{vaddr}/functions | List the functions referencing a global variable.
*AnalysesCoreApi* | [**v3_lookup_analysis_by_binary_id**](docs/AnalysesCoreApi.md#v3_lookup_analysis_by_binary_id) | **GET** /v3/analyses/lookup/{binary_id} | Look up the most recent analysis for a binary.
*AnalysesCoreApi* | [**v3_queue_binary_export**](docs/AnalysesCoreApi.md#v3_queue_binary_export) | **POST** /v3/analyses/{analysis_id}/binary-export | Queue a binary export
*AnalysesCoreApi* | [**v3_requeue_analysis**](docs/AnalysesCoreApi.md#v3_requeue_analysis) | **POST** /v3/analyses/{analysis_id}/requeue | Requeue an analysis
*AnalysesCoreApi* | [**v3_revoke_analysis_access**](docs/AnalysesCoreApi.md#v3_revoke_analysis_access) | **DELETE** /v3/analyses/{analysis_id}/access-rules | Stop sharing an analysis with a user or team
*AnalysesCoreApi* | [**v3_run_dynamic_execution_run_summary**](docs/AnalysesCoreApi.md#v3_run_dynamic_execution_run_summary) | **POST** /v3/analyses/{analysis_id}/dynamic-execution/runs/{run_id}/summary:run | Regenerate a run&#39;s dynamic execution summary.
*AnalysesCoreApi* | [**v3_search_tags**](docs/AnalysesCoreApi.md#v3_search_tags) | **GET** /v3/tags | Search tags
*AnalysesCoreApi* | [**v3_update_analysis**](docs/AnalysesCoreApi.md#v3_update_analysis) | **PATCH** /v3/analyses/{analysis_id} | Update an analysis.
*AnalysesCoreApi* | [**v3_update_analysis_global**](docs/AnalysesCoreApi.md#v3_update_analysis_global) | **PATCH** /v3/analyses/{analysis_id}/globals/{vaddr} | Edit a global variable.
*AnalysesCoreApi* | [**v3_update_analysis_tags**](docs/AnalysesCoreApi.md#v3_update_analysis_tags) | **PATCH** /v3/analyses/{analysis_id}/tags | Replace an analysis&#39; tags.
*AnalysesCoreApi* | [**v3_upgrade_analysis_model**](docs/AnalysesCoreApi.md#v3_upgrade_analysis_model) | **POST** /v3/analyses/{analysis_id}/upgrade-model | Re-analyse on the latest model
*AnalysesResultsMetadataApi* | [**get_analysis_functions_paginated**](docs/AnalysesResultsMetadataApi.md#get_analysis_functions_paginated) | **GET** /v2/analyses/{analysis_id}/functions | Get functions from analysis
*AnalysesResultsMetadataApi* | [**get_capabilities**](docs/AnalysesResultsMetadataApi.md#get_capabilities) | **GET** /v2/analyses/{analysis_id}/capabilities | Gets the capabilities from the analysis
*AnalysesResultsMetadataApi* | [**get_tags**](docs/AnalysesResultsMetadataApi.md#get_tags) | **GET** /v2/analyses/{analysis_id}/tags | Get function tags with maliciousness score
*AnalysesResultsMetadataApi* | [**v3_get_analysis_feedback**](docs/AnalysesResultsMetadataApi.md#v3_get_analysis_feedback) | **GET** /v3/analyses/{analysis_id}/feedback/{type} | Get the caller&#39;s feedback on an analysis.
*AnalysesResultsMetadataApi* | [**v3_get_analysis_xref**](docs/AnalysesResultsMetadataApi.md#v3_get_analysis_xref) | **GET** /v3/analyses/{analysis_id}/xrefs/{vaddr} | Look up xrefs by virtual address.
*AnalysesResultsMetadataApi* | [**v3_list_analysis_capabilities**](docs/AnalysesResultsMetadataApi.md#v3_list_analysis_capabilities) | **GET** /v3/analyses/{analysis_id}/capabilities | List the capabilities found in an analysis.
*AnalysesResultsMetadataApi* | [**v3_list_analysis_tags**](docs/AnalysesResultsMetadataApi.md#v3_list_analysis_tags) | **GET** /v3/analyses/{analysis_id}/tags | List the tags on an analysis.
*AnalysesResultsMetadataApi* | [**v3_upsert_analysis_feedback**](docs/AnalysesResultsMetadataApi.md#v3_upsert_analysis_feedback) | **PUT** /v3/analyses/{analysis_id}/feedback/{type} | Record feedback on an analysis.
*AnalysesXRefsApi* | [**get_xref_by_vaddr**](docs/AnalysesXRefsApi.md#get_xref_by_vaddr) | **GET** /v2/analyses/{analysis_id}/xrefs/{vaddr} | [Beta] Look up xrefs by virtual address
*AuthenticationUsersApi* | [**get_user**](docs/AuthenticationUsersApi.md#get_user) | **GET** /v2/users/{user_id} | Get a user&#39;s public information
*AuthenticationUsersApi* | [**get_user_activity**](docs/AuthenticationUsersApi.md#get_user_activity) | **GET** /v2/users/activity | Get auth user activity
*AuthenticationUsersApi* | [**submit_user_feedback**](docs/AuthenticationUsersApi.md#submit_user_feedback) | **POST** /v2/users/feedback | Submit feedback about the application
*AuthenticationUsersApi* | [**v3_get_user**](docs/AuthenticationUsersApi.md#v3_get_user) | **GET** /v3/users/{user_id} | Get a user&#39;s public information
*AuthenticationUsersApi* | [**v3_get_user_activity**](docs/AuthenticationUsersApi.md#v3_get_user_activity) | **GET** /v3/users/activity | Get the caller&#39;s activity feed
*AuthenticationUsersApi* | [**v3_list_principals**](docs/AuthenticationUsersApi.md#v3_list_principals) | **GET** /v3/principals | Search users and teams
*AuthenticationUsersApi* | [**v3_list_teams**](docs/AuthenticationUsersApi.md#v3_list_teams) | **GET** /v3/teams | Search teams
*AuthenticationUsersApi* | [**v3_list_users**](docs/AuthenticationUsersApi.md#v3_list_users) | **GET** /v3/users | Search users
*AuthenticationUsersApi* | [**v3_submit_user_feedback**](docs/AuthenticationUsersApi.md#v3_submit_user_feedback) | **POST** /v3/users/feedback | Submit feedback
*BillingApi* | [**v3_get_credit_estimates**](docs/BillingApi.md#v3_get_credit_estimates) | **GET** /v3/credit-estimates | Get credit estimates.
*BillingApi* | [**v3_list_user_credit_transactions**](docs/BillingApi.md#v3_list_user_credit_transactions) | **GET** /v3/users/{user_id}/credit-transactions | List a user&#39;s credit transactions
*BinariesApi* | [**download_zipped_binary**](docs/BinariesApi.md#download_zipped_binary) | **GET** /v2/binaries/{binary_id}/download-zipped | Downloads a zipped binary with password protection
*BinariesApi* | [**get_binary_additional_details**](docs/BinariesApi.md#get_binary_additional_details) | **GET** /v2/binaries/{binary_id}/additional-details | Gets the additional details of a binary
*BinariesApi* | [**get_binary_additional_details_0**](docs/BinariesApi.md#get_binary_additional_details_0) | **GET** /v3/binaries/{binary_id}/additional-details | Get additional details for a binary.
*BinariesApi* | [**get_binary_additional_details_status**](docs/BinariesApi.md#get_binary_additional_details_status) | **GET** /v2/binaries/{binary_id}/additional-details/status | Gets the status of the additional details task for a binary
*BinariesApi* | [**get_binary_additional_details_status_0**](docs/BinariesApi.md#get_binary_additional_details_status_0) | **GET** /v3/binaries/{binary_id}/additional-details/status | Get the additional-details extraction status for a binary.
*BinariesApi* | [**get_binary_details**](docs/BinariesApi.md#get_binary_details) | **GET** /v2/binaries/{binary_id}/details | Gets the details of a binary
*BinariesApi* | [**get_binary_die_info**](docs/BinariesApi.md#get_binary_die_info) | **GET** /v2/binaries/{binary_id}/die-info | Gets the die info of a binary
*BinariesApi* | [**get_binary_externals**](docs/BinariesApi.md#get_binary_externals) | **GET** /v2/binaries/{binary_id}/externals | Gets the external details of a binary
*BinariesApi* | [**get_binary_related_status**](docs/BinariesApi.md#get_binary_related_status) | **GET** /v2/binaries/{binary_id}/related/status | Gets the status of the unpack binary task for a binary
*BinariesApi* | [**get_related_binaries**](docs/BinariesApi.md#get_related_binaries) | **GET** /v2/binaries/{binary_id}/related | Gets the related binaries of a binary.
*BinariesApi* | [**v3_download_binary_zipped**](docs/BinariesApi.md#v3_download_binary_zipped) | **GET** /v3/binaries/{binary_id}/download-zipped | Download a binary as a password-protected zip.
*BinariesApi* | [**v3_get_binary_die_info**](docs/BinariesApi.md#v3_get_binary_die_info) | **GET** /v3/binaries/{binary_id}/die-info | Get Detect It Easy matches for a binary.
*BinariesApi* | [**v3_get_binary_externals**](docs/BinariesApi.md#v3_get_binary_externals) | **GET** /v3/binaries/{binary_id}/externals | Get third-party threat-intel lookups for a binary.
*BinariesApi* | [**v3_get_binary_related**](docs/BinariesApi.md#v3_get_binary_related) | **GET** /v3/binaries/{binary_id}/related | Get the binaries related to this one by unpacking.
*BinariesApi* | [**v3_get_binary_related_status**](docs/BinariesApi.md#v3_get_binary_related_status) | **GET** /v3/binaries/{binary_id}/related/status | Get the archive-unpacking status for a binary.
*BinariesApi* | [**v3_list_libraries**](docs/BinariesApi.md#v3_list_libraries) | **GET** /v3/libraries | Look up the libraries of binaries in the RevEng.AI library corpus.
*BinariesApi* | [**v3_list_malware_families**](docs/BinariesApi.md#v3_list_malware_families) | **GET** /v3/malware-families | Look up the malware families of binaries in the RevEng.AI malware corpus.
*BinariesApi* | [**v3_list_top_libraries**](docs/BinariesApi.md#v3_list_top_libraries) | **GET** /v3/libraries/top | List the libraries most matched in the last 7 days.
*BinariesApi* | [**v3_list_top_malware_families**](docs/BinariesApi.md#v3_list_top_malware_families) | **GET** /v3/malware-families/top | List the malware families most matched in the last 7 days.
*BinariesApi* | [**v3_search_binaries**](docs/BinariesApi.md#v3_search_binaries) | **GET** /v3/binaries | Search binaries
*BinariesApi* | [**v3_upload_file**](docs/BinariesApi.md#v3_upload_file) | **POST** /v3/upload | Upload a file.
*CollectionsApi* | [**create_collection**](docs/CollectionsApi.md#create_collection) | **POST** /v2/collections | Creates new collection information
*CollectionsApi* | [**delete_collection**](docs/CollectionsApi.md#delete_collection) | **DELETE** /v2/collections/{collection_id} | Deletes a collection
*CollectionsApi* | [**get_collection**](docs/CollectionsApi.md#get_collection) | **GET** /v2/collections/{collection_id} | Returns a collection
*CollectionsApi* | [**list_collections**](docs/CollectionsApi.md#list_collections) | **GET** /v2/collections | Gets basic collections information
*CollectionsApi* | [**update_collection**](docs/CollectionsApi.md#update_collection) | **PATCH** /v2/collections/{collection_id} | Updates a collection
*CollectionsApi* | [**update_collection_binaries**](docs/CollectionsApi.md#update_collection_binaries) | **PATCH** /v2/collections/{collection_id}/binaries | Updates a collection binaries
*CollectionsApi* | [**update_collection_tags**](docs/CollectionsApi.md#update_collection_tags) | **PATCH** /v2/collections/{collection_id}/tags | Updates a collection tags
*CollectionsApi* | [**v3_add_collection_binaries**](docs/CollectionsApi.md#v3_add_collection_binaries) | **POST** /v3/collections/{collection_id}/binaries | Add binaries to a collection.
*CollectionsApi* | [**v3_create_collection**](docs/CollectionsApi.md#v3_create_collection) | **POST** /v3/collections | Create a collection.
*CollectionsApi* | [**v3_delete_collection**](docs/CollectionsApi.md#v3_delete_collection) | **DELETE** /v3/collections/{collection_id} | Delete a collection.
*CollectionsApi* | [**v3_get_collection**](docs/CollectionsApi.md#v3_get_collection) | **GET** /v3/collections/{collection_id} | Get a collection.
*CollectionsApi* | [**v3_list_collection_analyses**](docs/CollectionsApi.md#v3_list_collection_analyses) | **GET** /v3/collections/{collection_id}/analyses | List the analyses in a collection
*CollectionsApi* | [**v3_list_collections**](docs/CollectionsApi.md#v3_list_collections) | **GET** /v3/collections | List collections.
*CollectionsApi* | [**v3_patch_collection**](docs/CollectionsApi.md#v3_patch_collection) | **PATCH** /v3/collections/{collection_id} | Update a collection.
*CollectionsApi* | [**v3_patch_collection_binaries**](docs/CollectionsApi.md#v3_patch_collection_binaries) | **PATCH** /v3/collections/{collection_id}/binaries | Replace the binaries in a collection.
*CollectionsApi* | [**v3_patch_collection_tags**](docs/CollectionsApi.md#v3_patch_collection_tags) | **PATCH** /v3/collections/{collection_id}/tags | Replace the tags on a collection.
*CollectionsApi* | [**v3_remove_collection_binaries**](docs/CollectionsApi.md#v3_remove_collection_binaries) | **DELETE** /v3/collections/{collection_id}/binaries | Remove binaries from a collection.
*ConfigApi* | [**get_config**](docs/ConfigApi.md#get_config) | **GET** /v2/config | Get Config
*ConfigApi* | [**v3_get_config**](docs/ConfigApi.md#v3_get_config) | **GET** /v3/config | Get client configuration.
*ConfigApi* | [**v3_get_models**](docs/ConfigApi.md#v3_get_models) | **GET** /v3/models | Get the models available for analysis.
*ConversationsApi* | [**cancel_run**](docs/ConversationsApi.md#cancel_run) | **POST** /v2/conversations/{id}/cancel | Cancel an active run
*ConversationsApi* | [**confirm_tool**](docs/ConversationsApi.md#confirm_tool) | **POST** /v2/conversations/{id}/confirm | Approve or reject a pending tool confirmation
*ConversationsApi* | [**create_conversation**](docs/ConversationsApi.md#create_conversation) | **POST** /v2/conversations | Create a new conversation
*ConversationsApi* | [**get_conversation**](docs/ConversationsApi.md#get_conversation) | **GET** /v2/conversations/{id} | Get a conversation with its events
*ConversationsApi* | [**list_conversations**](docs/ConversationsApi.md#list_conversations) | **GET** /v2/conversations | List conversations for the authenticated user
*ConversationsApi* | [**send_message**](docs/ConversationsApi.md#send_message) | **POST** /v2/conversations/{id}/messages | Send a message and start an agentic run
*ConversationsApi* | [**stream_events**](docs/ConversationsApi.md#stream_events) | **GET** /v2/conversations/{id}/events | Stream conversation events (SSE)
*DataTypesApi* | [**v3_copy_function_signatures**](docs/DataTypesApi.md#v3_copy_function_signatures) | **POST** /v3/analyses/{analysis_id}/signatures/copy | Copy function signatures
*DataTypesApi* | [**v3_create_analysis_data_types**](docs/DataTypesApi.md#v3_create_analysis_data_types) | **POST** /v3/analyses/{analysis_id}/data-types | Create an analysis&#39;s data types
*DataTypesApi* | [**v3_get_analysis_data_type**](docs/DataTypesApi.md#v3_get_analysis_data_type) | **GET** /v3/analyses/{analysis_id}/data-types/{data_type_id} | Get one of an analysis&#39;s data types
*DataTypesApi* | [**v3_get_analysis_data_type_history**](docs/DataTypesApi.md#v3_get_analysis_data_type_history) | **GET** /v3/analyses/{analysis_id}/data-types/{data_type_id}/history | Get a data type&#39;s edit history
*DataTypesApi* | [**v3_get_function_signature**](docs/DataTypesApi.md#v3_get_function_signature) | **GET** /v3/analyses/{analysis_id}/functions/{function_id}/signature | Get a function&#39;s signature
*DataTypesApi* | [**v3_get_function_signature_history**](docs/DataTypesApi.md#v3_get_function_signature_history) | **GET** /v3/analyses/{analysis_id}/functions/{function_id}/signature/history | Get a function signature&#39;s edit history
*DataTypesApi* | [**v3_list_analysis_data_types**](docs/DataTypesApi.md#v3_list_analysis_data_types) | **GET** /v3/analyses/{analysis_id}/data-types | List an analysis&#39;s data types
*DataTypesApi* | [**v3_list_data_type_functions**](docs/DataTypesApi.md#v3_list_data_type_functions) | **GET** /v3/analyses/{analysis_id}/data-types/{data_type_id}/functions | List the functions using a data type
*DataTypesApi* | [**v3_list_function_signatures**](docs/DataTypesApi.md#v3_list_function_signatures) | **GET** /v3/functions/signatures | Get signatures for many functions
*DataTypesApi* | [**v3_update_analysis_data_types**](docs/DataTypesApi.md#v3_update_analysis_data_types) | **PUT** /v3/analyses/{analysis_id}/data-types | Update an analysis&#39;s data types
*DataTypesApi* | [**v3_update_function_signature**](docs/DataTypesApi.md#v3_update_function_signature) | **PUT** /v3/analyses/{analysis_id}/functions/{function_id}/signature | Update a function&#39;s signature
*ExternalSourcesApi* | [**v3_get_virustotal_scan_operation**](docs/ExternalSourcesApi.md#v3_get_virustotal_scan_operation) | **GET** /v3/operations/virustotal-scan/{binary_id} | Get a VirusTotal scan operation.
*ExternalSourcesApi* | [**v3_run_virustotal_scan**](docs/ExternalSourcesApi.md#v3_run_virustotal_scan) | **POST** /v3/binaries/{binary_id}/virustotal-scan:run | Trigger a VirusTotal lookup for a binary.
*FunctionGroupsApi* | [**v3_add_function_group_functions**](docs/FunctionGroupsApi.md#v3_add_function_group_functions) | **POST** /v3/function-groups/{function_group_id}/functions | Add functions to a function group.
*FunctionGroupsApi* | [**v3_create_function_group**](docs/FunctionGroupsApi.md#v3_create_function_group) | **POST** /v3/function-groups | Create a function group.
*FunctionGroupsApi* | [**v3_delete_function_group**](docs/FunctionGroupsApi.md#v3_delete_function_group) | **DELETE** /v3/function-groups/{function_group_id} | Delete a function group.
*FunctionGroupsApi* | [**v3_get_function_group**](docs/FunctionGroupsApi.md#v3_get_function_group) | **GET** /v3/function-groups/{function_group_id} | Get a function group.
*FunctionGroupsApi* | [**v3_list_function_groups**](docs/FunctionGroupsApi.md#v3_list_function_groups) | **GET** /v3/function-groups | List function groups.
*FunctionGroupsApi* | [**v3_remove_function_group_functions**](docs/FunctionGroupsApi.md#v3_remove_function_group_functions) | **DELETE** /v3/function-groups/{function_group_id}/functions | Remove functions from a function group.
*FunctionsAIDecompilationApi* | [**create_ai_decompilation**](docs/FunctionsAIDecompilationApi.md#create_ai_decompilation) | **POST** /v3/functions/{function_id}/ai-decompilation | Start AI decompilation
*FunctionsAIDecompilationApi* | [**delete_ai_decompilation_inline_comment**](docs/FunctionsAIDecompilationApi.md#delete_ai_decompilation_inline_comment) | **DELETE** /v3/functions/{function_id}/ai-decompilation/inline-comments/{line} | Delete a single inline comment
*FunctionsAIDecompilationApi* | [**get_ai_decompilation**](docs/FunctionsAIDecompilationApi.md#get_ai_decompilation) | **GET** /v3/functions/{function_id}/ai-decompilation | Get AI decompilation result
*FunctionsAIDecompilationApi* | [**get_ai_decompilation_inline_comments**](docs/FunctionsAIDecompilationApi.md#get_ai_decompilation_inline_comments) | **GET** /v3/functions/{function_id}/ai-decompilation/inline-comments | Get AI decompilation inline comments
*FunctionsAIDecompilationApi* | [**get_ai_decompilation_inline_comments_status**](docs/FunctionsAIDecompilationApi.md#get_ai_decompilation_inline_comments_status) | **GET** /v3/functions/{function_id}/ai-decompilation/inline-comments/status | Get inline comments generation workflow status
*FunctionsAIDecompilationApi* | [**get_ai_decompilation_rating**](docs/FunctionsAIDecompilationApi.md#get_ai_decompilation_rating) | **GET** /v2/functions/{function_id}/ai-decompilation/rating | Get rating for AI decompilation
*FunctionsAIDecompilationApi* | [**get_ai_decompilation_status**](docs/FunctionsAIDecompilationApi.md#get_ai_decompilation_status) | **GET** /v3/functions/{function_id}/ai-decompilation/status | Get AI decompilation workflow status
*FunctionsAIDecompilationApi* | [**get_ai_decompilation_summary**](docs/FunctionsAIDecompilationApi.md#get_ai_decompilation_summary) | **GET** /v3/functions/{function_id}/ai-decompilation/summary | Get AI decompilation summary
*FunctionsAIDecompilationApi* | [**get_ai_decompilation_summary_status**](docs/FunctionsAIDecompilationApi.md#get_ai_decompilation_summary_status) | **GET** /v3/functions/{function_id}/ai-decompilation/summary/status | Get summary generation workflow status
*FunctionsAIDecompilationApi* | [**patch_ai_decompilation_inline_comment**](docs/FunctionsAIDecompilationApi.md#patch_ai_decompilation_inline_comment) | **PATCH** /v3/functions/{function_id}/ai-decompilation/inline-comments | Update a single inline comment
*FunctionsAIDecompilationApi* | [**regenerate_ai_decompilation_inline_comments**](docs/FunctionsAIDecompilationApi.md#regenerate_ai_decompilation_inline_comments) | **POST** /v3/functions/{function_id}/ai-decompilation/inline-comments | Regenerate AI decompilation inline comments
*FunctionsAIDecompilationApi* | [**regenerate_ai_decompilation_summary**](docs/FunctionsAIDecompilationApi.md#regenerate_ai_decompilation_summary) | **POST** /v3/functions/{function_id}/ai-decompilation/summary | Regenerate AI decompilation summary
*FunctionsAIDecompilationApi* | [**stream_ai_decompilation**](docs/FunctionsAIDecompilationApi.md#stream_ai_decompilation) | **GET** /v3/functions/{function_id}/ai-decompilation/events | Stream live AI decompilation output (SSE)
*FunctionsAIDecompilationApi* | [**upsert_ai_decompilation_rating**](docs/FunctionsAIDecompilationApi.md#upsert_ai_decompilation_rating) | **PATCH** /v2/functions/{function_id}/ai-decompilation/rating | Upsert rating for AI decompilation
*FunctionsAIDecompilationApi* | [**v3_abort_ai_decompilation_postprocess**](docs/FunctionsAIDecompilationApi.md#v3_abort_ai_decompilation_postprocess) | **POST** /v3/functions/{function_id}/ai-decompilation/postprocess/abort | Stop AI decompilation post-processing
*FunctionsAIDecompilationApi* | [**v3_accept_ai_decompilation_type_suggestions**](docs/FunctionsAIDecompilationApi.md#v3_accept_ai_decompilation_type_suggestions) | **POST** /v3/functions/{function_id}/ai-decompilation/type-suggestions/accept | Accept AI decompilation type suggestions
*FunctionsAIDecompilationApi* | [**v3_get_ai_decompilation_line_attributions**](docs/FunctionsAIDecompilationApi.md#v3_get_ai_decompilation_line_attributions) | **GET** /v3/functions/{function_id}/ai-decompilation/line-attributions | Get AI decompilation line attributions
*FunctionsAIDecompilationApi* | [**v3_get_ai_decompilation_rating**](docs/FunctionsAIDecompilationApi.md#v3_get_ai_decompilation_rating) | **GET** /v3/functions/{function_id}/ai-decompilation/rating | Get AI decompilation rating
*FunctionsAIDecompilationApi* | [**v3_get_ai_decompilation_tokens**](docs/FunctionsAIDecompilationApi.md#v3_get_ai_decompilation_tokens) | **GET** /v3/functions/{function_id}/ai-decompilation/tokens | Get AI decompilation tokens and user overrides
*FunctionsAIDecompilationApi* | [**v3_get_ai_decompilation_type_suggestions**](docs/FunctionsAIDecompilationApi.md#v3_get_ai_decompilation_type_suggestions) | **GET** /v3/functions/{function_id}/ai-decompilation/type-suggestions | Get AI decompilation type suggestions
*FunctionsAIDecompilationApi* | [**v3_get_ai_decompilation_type_suggestions_status**](docs/FunctionsAIDecompilationApi.md#v3_get_ai_decompilation_type_suggestions_status) | **GET** /v3/functions/{function_id}/ai-decompilation/type-suggestions/status | Get type suggestion workflow status
*FunctionsAIDecompilationApi* | [**v3_regenerate_ai_decompilation_type_suggestions**](docs/FunctionsAIDecompilationApi.md#v3_regenerate_ai_decompilation_type_suggestions) | **POST** /v3/functions/{function_id}/ai-decompilation/type-suggestions | Regenerate AI decompilation type suggestions
*FunctionsAIDecompilationApi* | [**v3_upsert_ai_decompilation_overrides**](docs/FunctionsAIDecompilationApi.md#v3_upsert_ai_decompilation_overrides) | **PATCH** /v3/functions/{function_id}/ai-decompilation/overrides | Upsert variable/function name overrides
*FunctionsAIDecompilationApi* | [**v3_upsert_ai_decompilation_rating**](docs/FunctionsAIDecompilationApi.md#v3_upsert_ai_decompilation_rating) | **PATCH** /v3/functions/{function_id}/ai-decompilation/rating | Upsert AI decompilation rating
*FunctionsCoreApi* | [**add_function_callee**](docs/FunctionsCoreApi.md#add_function_callee) | **POST** /v3/functions/{function_id}/callees | Add a callee to a function
*FunctionsCoreApi* | [**add_user_string_to_function**](docs/FunctionsCoreApi.md#add_user_string_to_function) | **POST** /v3/functions/{function_id}/user-provided-strings | Add a user-provided string to a function.
*FunctionsCoreApi* | [**get_function_blocks**](docs/FunctionsCoreApi.md#get_function_blocks) | **GET** /v2/functions/{function_id}/blocks | Get disassembly blocks related to the function
*FunctionsCoreApi* | [**get_function_blocks_0**](docs/FunctionsCoreApi.md#get_function_blocks_0) | **GET** /v3/functions/{function_id}/blocks | Get function disassembly
*FunctionsCoreApi* | [**get_function_callees_callers**](docs/FunctionsCoreApi.md#get_function_callees_callers) | **GET** /v2/functions/{function_id}/callees_callers | Get list of functions that call or are called by the specified function
*FunctionsCoreApi* | [**get_function_callees_callers_0**](docs/FunctionsCoreApi.md#get_function_callees_callers_0) | **GET** /v3/functions/{function_id}/callees-callers | Get callees and callers for a function
*FunctionsCoreApi* | [**get_function_callees_callers_bulk**](docs/FunctionsCoreApi.md#get_function_callees_callers_bulk) | **GET** /v2/functions/callees_callers | Get list of functions that call or are called for a list of functions
*FunctionsCoreApi* | [**get_function_capabilities**](docs/FunctionsCoreApi.md#get_function_capabilities) | **GET** /v2/functions/{function_id}/capabilities | Retrieve a functions capabilities
*FunctionsCoreApi* | [**get_function_capabilities_0**](docs/FunctionsCoreApi.md#get_function_capabilities_0) | **GET** /v3/functions/{function_id}/capabilities | Get capabilities for a function
*FunctionsCoreApi* | [**get_function_details**](docs/FunctionsCoreApi.md#get_function_details) | **GET** /v2/functions/{function_id} | Get function details
*FunctionsCoreApi* | [**get_function_details_0**](docs/FunctionsCoreApi.md#get_function_details_0) | **GET** /v3/functions/{function_id} | Get function details
*FunctionsCoreApi* | [**get_function_indirect_call_sites**](docs/FunctionsCoreApi.md#get_function_indirect_call_sites) | **GET** /v3/functions/{function_id}/indirect-call-sites | Get indirect call sites for a function
*FunctionsCoreApi* | [**get_function_strings**](docs/FunctionsCoreApi.md#get_function_strings) | **GET** /v3/functions/{function_id}/strings | List strings for a function.
*FunctionsCoreApi* | [**get_functions_callees_callers**](docs/FunctionsCoreApi.md#get_functions_callees_callers) | **GET** /v3/functions/callees-callers | Get callees and callers for many functions
*FunctionsCoreApi* | [**get_functions_matches**](docs/FunctionsCoreApi.md#get_functions_matches) | **GET** /v3/functions/matches | Get function-matching results for an explicit set of functions
*FunctionsCoreApi* | [**get_functions_matching_status**](docs/FunctionsCoreApi.md#get_functions_matching_status) | **GET** /v3/functions/matches/status | Get function-matching status for an explicit set of functions
*FunctionsCoreApi* | [**get_imported_function**](docs/FunctionsCoreApi.md#get_imported_function) | **GET** /v3/analyses/{analysis_id}/imported-functions/{imported_function_id} | Get an imported function with its callers
*FunctionsCoreApi* | [**list_analysis_functions**](docs/FunctionsCoreApi.md#list_analysis_functions) | **GET** /v3/analyses/{analysis_id}/functions | List functions in an analysis
*FunctionsCoreApi* | [**list_imported_functions**](docs/FunctionsCoreApi.md#list_imported_functions) | **GET** /v3/analyses/{analysis_id}/imported-functions | List imported functions in an analysis
*FunctionsCoreApi* | [**start_functions_matching**](docs/FunctionsCoreApi.md#start_functions_matching) | **POST** /v3/functions/matches | Start function matching for an explicit set of functions
*FunctionsCoreApi* | [**v3_canonicalize_function_names**](docs/FunctionsCoreApi.md#v3_canonicalize_function_names) | **POST** /v3/functions/canonical-names | Canonicalize a batch of function names
*FunctionsCoreApi* | [**v3_get_analysis_func_maps**](docs/FunctionsCoreApi.md#v3_get_analysis_func_maps) | **GET** /v3/analyses/{analysis_id}/func-maps | Get function ID/address maps for an analysis
*FunctionsCoreApi* | [**v3_get_function_feedback**](docs/FunctionsCoreApi.md#v3_get_function_feedback) | **GET** /v3/functions/{function_id}/feedback/{type} | Get the caller&#39;s feedback on a function.
*FunctionsCoreApi* | [**v3_list_function_globals**](docs/FunctionsCoreApi.md#v3_list_function_globals) | **GET** /v3/functions/{function_id}/globals | List the global variables a function references.
*FunctionsCoreApi* | [**v3_search_functions**](docs/FunctionsCoreApi.md#v3_search_functions) | **GET** /v3/functions | Search functions
*FunctionsCoreApi* | [**v3_upsert_function_feedback**](docs/FunctionsCoreApi.md#v3_upsert_function_feedback) | **PUT** /v3/functions/{function_id}/feedback/{type} | Record feedback on a function.
*FunctionsRenamingHistoryApi* | [**batch_rename_function**](docs/FunctionsRenamingHistoryApi.md#batch_rename_function) | **POST** /v2/functions/rename/batch | Batch Rename Functions
*FunctionsRenamingHistoryApi* | [**batch_rename_functions**](docs/FunctionsRenamingHistoryApi.md#batch_rename_functions) | **POST** /v3/functions/rename | Batch rename functions
*FunctionsRenamingHistoryApi* | [**get_function_history**](docs/FunctionsRenamingHistoryApi.md#get_function_history) | **GET** /v3/functions/{function_id}/history | Get function name history
*FunctionsRenamingHistoryApi* | [**get_function_name_history**](docs/FunctionsRenamingHistoryApi.md#get_function_name_history) | **GET** /v2/functions/history/{function_id} | Get Function Name History
*FunctionsRenamingHistoryApi* | [**rename_function**](docs/FunctionsRenamingHistoryApi.md#rename_function) | **POST** /v3/functions/{function_id}/rename | Rename a function
*FunctionsRenamingHistoryApi* | [**rename_function_id**](docs/FunctionsRenamingHistoryApi.md#rename_function_id) | **POST** /v2/functions/rename/{function_id} | Rename Function
*FunctionsRenamingHistoryApi* | [**revert_function_name**](docs/FunctionsRenamingHistoryApi.md#revert_function_name) | **POST** /v2/functions/history/{function_id}/{history_id} | Revert the function name
*FunctionsRenamingHistoryApi* | [**revert_function_name_0**](docs/FunctionsRenamingHistoryApi.md#revert_function_name_0) | **POST** /v3/functions/{function_id}/history/{history_id}/revert | Revert function name
*IAMUsersApi* | [**get_me**](docs/IAMUsersApi.md#get_me) | **GET** /v2/iam/me | Get current user
*IAMUsersApi* | [**get_my_permissions**](docs/IAMUsersApi.md#get_my_permissions) | **GET** /v2/iam/me/permissions | Get current user permissions
*InvestigationsApi* | [**v3_analyse_investigation_evidence**](docs/InvestigationsApi.md#v3_analyse_investigation_evidence) | **POST** /v3/investigations/{investigation_id}/evidence/{evidence_id}/analyse | Analyse a file held as evidence of an investigation.
*InvestigationsApi* | [**v3_create_investigation**](docs/InvestigationsApi.md#v3_create_investigation) | **POST** /v3/investigations | Create an investigation.
*InvestigationsApi* | [**v3_create_investigation_conversation**](docs/InvestigationsApi.md#v3_create_investigation_conversation) | **POST** /v3/investigations/{investigation_id}/conversations | Get or start the conversation of an investigation.
*InvestigationsApi* | [**v3_delete_investigation**](docs/InvestigationsApi.md#v3_delete_investigation) | **DELETE** /v3/investigations/{investigation_id} | Delete an investigation.
*InvestigationsApi* | [**v3_delete_investigation_evidence**](docs/InvestigationsApi.md#v3_delete_investigation_evidence) | **DELETE** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Remove a piece of evidence from an investigation.
*InvestigationsApi* | [**v3_download_investigation_evidence**](docs/InvestigationsApi.md#v3_download_investigation_evidence) | **GET** /v3/investigations/{investigation_id}/evidence/{evidence_id}/download | Download a piece of evidence of an investigation.
*InvestigationsApi* | [**v3_download_investigation_export**](docs/InvestigationsApi.md#v3_download_investigation_export) | **GET** /v3/investigations/{investigation_id}/export/{task_id} | Download an investigation export.
*InvestigationsApi* | [**v3_extract_investigation_evidence**](docs/InvestigationsApi.md#v3_extract_investigation_evidence) | **POST** /v3/investigations/{investigation_id}/evidence/{evidence_id}/extract | Extract an archive held as evidence of an investigation.
*InvestigationsApi* | [**v3_get_investigation**](docs/InvestigationsApi.md#v3_get_investigation) | **GET** /v3/investigations/{investigation_id} | Get an investigation.
*InvestigationsApi* | [**v3_get_investigation_evidence**](docs/InvestigationsApi.md#v3_get_investigation_evidence) | **GET** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Get one piece of evidence of an investigation.
*InvestigationsApi* | [**v3_get_investigation_export_operation**](docs/InvestigationsApi.md#v3_get_investigation_export_operation) | **GET** /v3/operations/investigation-export/{task_id} | Get an investigation export operation.
*InvestigationsApi* | [**v3_get_investigation_finding**](docs/InvestigationsApi.md#v3_get_investigation_finding) | **GET** /v3/investigations/{investigation_id}/findings/{finding_id} | Get a finding of an investigation.
*InvestigationsApi* | [**v3_list_investigation_agent_runs**](docs/InvestigationsApi.md#v3_list_investigation_agent_runs) | **GET** /v3/investigations/agent-runs | List agent runs on investigations.
*InvestigationsApi* | [**v3_list_investigation_conversations**](docs/InvestigationsApi.md#v3_list_investigation_conversations) | **GET** /v3/investigations/{investigation_id}/conversations | List the conversations of an investigation.
*InvestigationsApi* | [**v3_list_investigation_events**](docs/InvestigationsApi.md#v3_list_investigation_events) | **GET** /v3/investigations/{investigation_id}/events | List an investigation&#39;s events.
*InvestigationsApi* | [**v3_list_investigation_evidence**](docs/InvestigationsApi.md#v3_list_investigation_evidence) | **GET** /v3/investigations/{investigation_id}/evidence | List the evidence of an investigation.
*InvestigationsApi* | [**v3_list_investigation_findings**](docs/InvestigationsApi.md#v3_list_investigation_findings) | **GET** /v3/investigations/{investigation_id}/findings | List the findings of an investigation.
*InvestigationsApi* | [**v3_list_investigation_spend**](docs/InvestigationsApi.md#v3_list_investigation_spend) | **GET** /v3/investigations/{investigation_id}/spend | List what an investigation spent.
*InvestigationsApi* | [**v3_list_investigations**](docs/InvestigationsApi.md#v3_list_investigations) | **GET** /v3/investigations | List investigations.
*InvestigationsApi* | [**v3_patch_investigation**](docs/InvestigationsApi.md#v3_patch_investigation) | **PATCH** /v3/investigations/{investigation_id} | Update an investigation.
*InvestigationsApi* | [**v3_patch_investigation_evidence**](docs/InvestigationsApi.md#v3_patch_investigation_evidence) | **PATCH** /v3/investigations/{investigation_id}/evidence/{evidence_id} | Rename a piece of evidence of an investigation.
*InvestigationsApi* | [**v3_queue_investigation_export**](docs/InvestigationsApi.md#v3_queue_investigation_export) | **POST** /v3/investigations/{investigation_id}:export | Start exporting an investigation.
*InvestigationsApi* | [**v3_set_investigation_budget**](docs/InvestigationsApi.md#v3_set_investigation_budget) | **PUT** /v3/investigations/{investigation_id}/budget | Set the budget of an investigation.
*InvestigationsApi* | [**v3_upload_investigation_evidence**](docs/InvestigationsApi.md#v3_upload_investigation_evidence) | **POST** /v3/investigations/{investigation_id}/evidence | Upload a file as evidence of an investigation.
*InvestigationsApi* | [**v3_websocket**](docs/InvestigationsApi.md#v3_websocket) | **GET** /v3/ws | Open the WebSocket.
*ModelsApi* | [**get_models**](docs/ModelsApi.md#get_models) | **GET** /v2/models | Gets models
*ReportsApi* | [**create_pdf_report**](docs/ReportsApi.md#create_pdf_report) | **POST** /v3/analyses/{analysis_id}/pdf | Start PDF report generation
*ReportsApi* | [**download_pdf_report**](docs/ReportsApi.md#download_pdf_report) | **GET** /v3/analyses/{analysis_id}/pdf | Download generated PDF report
*ReportsApi* | [**get_pdf_report_status**](docs/ReportsApi.md#get_pdf_report_status) | **GET** /v3/analyses/{analysis_id}/pdf/status | Get PDF report workflow status
*SearchApi* | [**search_binaries**](docs/SearchApi.md#search_binaries) | **GET** /v2/search/binaries | Binaries search
*SearchApi* | [**search_collections**](docs/SearchApi.md#search_collections) | **GET** /v2/search/collections | Collections search
*SearchApi* | [**search_functions**](docs/SearchApi.md#search_functions) | **GET** /v2/search/functions | Functions search
*SearchApi* | [**search_tags**](docs/SearchApi.md#search_tags) | **GET** /v2/search/tags | Tags search


## Documentation For Models

 - [APICombinationEvidence](docs/APICombinationEvidence.md)
 - [APIError](docs/APIError.md)
 - [AbortPostprocessOutputBody](docs/AbortPostprocessOutputBody.md)
 - [AcceptTypeSuggestionsInputBody](docs/AcceptTypeSuggestionsInputBody.md)
 - [AcceptTypeSuggestionsOutputBody](docs/AcceptTypeSuggestionsOutputBody.md)
 - [AcceptedType](docs/AcceptedType.md)
 - [AccessRuleBody](docs/AccessRuleBody.md)
 - [ActivityBody](docs/ActivityBody.md)
 - [AddCalleeInputBody](docs/AddCalleeInputBody.md)
 - [AddCollectionBinariesInputBody](docs/AddCollectionBinariesInputBody.md)
 - [AddIOCInputBody](docs/AddIOCInputBody.md)
 - [AddIssuerDomainInputBody](docs/AddIssuerDomainInputBody.md)
 - [AddOwnerInputBody](docs/AddOwnerInputBody.md)
 - [AddTeamMemberInputBody](docs/AddTeamMemberInputBody.md)
 - [AddTrialMembersInputBody](docs/AddTrialMembersInputBody.md)
 - [AddUserStringInputBody](docs/AddUserStringInputBody.md)
 - [AddUserStringToFunctionInputBody](docs/AddUserStringToFunctionInputBody.md)
 - [AdditionalDetailsStatusResponse](docs/AdditionalDetailsStatusResponse.md)
 - [AgentBody](docs/AgentBody.md)
 - [AgentCompletedBody](docs/AgentCompletedBody.md)
 - [AgentRunBody](docs/AgentRunBody.md)
 - [AgentRunCardBody](docs/AgentRunCardBody.md)
 - [AgentRunIOCBody](docs/AgentRunIOCBody.md)
 - [AgentRunUpdateAgent](docs/AgentRunUpdateAgent.md)
 - [AgentRunUpdateCard](docs/AgentRunUpdateCard.md)
 - [AgentRunUpdateData](docs/AgentRunUpdateData.md)
 - [AgentRunUpdateIOC](docs/AgentRunUpdateIOC.md)
 - [AgentRunUpdatedData](docs/AgentRunUpdatedData.md)
 - [AgentRunUpdatedEvent](docs/AgentRunUpdatedEvent.md)
 - [AgentStatusCountsBody](docs/AgentStatusCountsBody.md)
 - [AgentWorkflowUsageOutputBody](docs/AgentWorkflowUsageOutputBody.md)
 - [AiDecompilationRating](docs/AiDecompilationRating.md)
 - [AllAnalysesRecordBody](docs/AllAnalysesRecordBody.md)
 - [AnalyseEvidenceOperation](docs/AnalyseEvidenceOperation.md)
 - [AnalyseEvidenceRequest](docs/AnalyseEvidenceRequest.md)
 - [AnalysisAccessBody](docs/AnalysisAccessBody.md)
 - [AnalysisAccessInfo](docs/AnalysisAccessInfo.md)
 - [AnalysisBasicInfoOutputBody](docs/AnalysisBasicInfoOutputBody.md)
 - [AnalysisBulkAddTagsRequest](docs/AnalysisBulkAddTagsRequest.md)
 - [AnalysisBulkAddTagsResponse](docs/AnalysisBulkAddTagsResponse.md)
 - [AnalysisBulkAddTagsResponseItem](docs/AnalysisBulkAddTagsResponseItem.md)
 - [AnalysisCapabilitiesOutputBody](docs/AnalysisCapabilitiesOutputBody.md)
 - [AnalysisCapabilityBody](docs/AnalysisCapabilityBody.md)
 - [AnalysisConfig](docs/AnalysisConfig.md)
 - [AnalysisConfigSnapshot](docs/AnalysisConfigSnapshot.md)
 - [AnalysisCreateRequest](docs/AnalysisCreateRequest.md)
 - [AnalysisCreateResponse](docs/AnalysisCreateResponse.md)
 - [AnalysisDataTypesGroup](docs/AnalysisDataTypesGroup.md)
 - [AnalysisDataTypesOutputBody](docs/AnalysisDataTypesOutputBody.md)
 - [AnalysisDetailOutputBody](docs/AnalysisDetailOutputBody.md)
 - [AnalysisDetailResponse](docs/AnalysisDetailResponse.md)
 - [AnalysisFunctionEntry](docs/AnalysisFunctionEntry.md)
 - [AnalysisFunctionMapping](docs/AnalysisFunctionMapping.md)
 - [AnalysisFunctionsList](docs/AnalysisFunctionsList.md)
 - [AnalysisIOC](docs/AnalysisIOC.md)
 - [AnalysisLogEntry](docs/AnalysisLogEntry.md)
 - [AnalysisLogMessage](docs/AnalysisLogMessage.md)
 - [AnalysisLogs](docs/AnalysisLogs.md)
 - [AnalysisOperationBody](docs/AnalysisOperationBody.md)
 - [AnalysisOperationsOutputBody](docs/AnalysisOperationsOutputBody.md)
 - [AnalysisRecord](docs/AnalysisRecord.md)
 - [AnalysisRecordBody](docs/AnalysisRecordBody.md)
 - [AnalysisReport](docs/AnalysisReport.md)
 - [AnalysisRequirement](docs/AnalysisRequirement.md)
 - [AnalysisScope](docs/AnalysisScope.md)
 - [AnalysisStringFunction](docs/AnalysisStringFunction.md)
 - [AnalysisStringItem](docs/AnalysisStringItem.md)
 - [AnalysisTagBody](docs/AnalysisTagBody.md)
 - [AnalysisTags](docs/AnalysisTags.md)
 - [AnalysisTagsOutputBody](docs/AnalysisTagsOutputBody.md)
 - [AnalysisUpdateRequest](docs/AnalysisUpdateRequest.md)
 - [AnalysisUpdateTagsRequest](docs/AnalysisUpdateTagsRequest.md)
 - [AnalysisUpdateTagsResponse](docs/AnalysisUpdateTagsResponse.md)
 - [AnalysisXrefOutputBody](docs/AnalysisXrefOutputBody.md)
 - [ApiCall](docs/ApiCall.md)
 - [ApiKeyBody](docs/ApiKeyBody.md)
 - [AppApiRestV2AgentSchemaCapability](docs/AppApiRestV2AgentSchemaCapability.md)
 - [AppApiRestV2AnalysesEnumsOrderBy](docs/AppApiRestV2AnalysesEnumsOrderBy.md)
 - [AppApiRestV2CollectionsEnumsOrderBy](docs/AppApiRestV2CollectionsEnumsOrderBy.md)
 - [AppApiRestV2InfoTypesCapability](docs/AppApiRestV2InfoTypesCapability.md)
 - [ArchiveContentEntry](docs/ArchiveContentEntry.md)
 - [ArrayDataType](docs/ArrayDataType.md)
 - [ArrayDefinition](docs/ArrayDefinition.md)
 - [Artifact](docs/Artifact.md)
 - [AttemptFailedEvent](docs/AttemptFailedEvent.md)
 - [AttemptStartedEvent](docs/AttemptStartedEvent.md)
 - [AutoRunAgents](docs/AutoRunAgents.md)
 - [AutoRunAgentsBody](docs/AutoRunAgentsBody.md)
 - [AutoUnstripStatusOutputBody](docs/AutoUnstripStatusOutputBody.md)
 - [BaseDataType](docs/BaseDataType.md)
 - [BaseResponse](docs/BaseResponse.md)
 - [BaseResponseAdditionalDetailsStatusResponse](docs/BaseResponseAdditionalDetailsStatusResponse.md)
 - [BaseResponseAnalysisBulkAddTagsResponse](docs/BaseResponseAnalysisBulkAddTagsResponse.md)
 - [BaseResponseAnalysisCreateResponse](docs/BaseResponseAnalysisCreateResponse.md)
 - [BaseResponseAnalysisDetailResponse](docs/BaseResponseAnalysisDetailResponse.md)
 - [BaseResponseAnalysisFunctionMapping](docs/BaseResponseAnalysisFunctionMapping.md)
 - [BaseResponseAnalysisFunctionsList](docs/BaseResponseAnalysisFunctionsList.md)
 - [BaseResponseAnalysisTags](docs/BaseResponseAnalysisTags.md)
 - [BaseResponseAnalysisUpdateTagsResponse](docs/BaseResponseAnalysisUpdateTagsResponse.md)
 - [BaseResponseBasic](docs/BaseResponseBasic.md)
 - [BaseResponseBinariesRelatedStatusResponse](docs/BaseResponseBinariesRelatedStatusResponse.md)
 - [BaseResponseBinaryAdditionalResponse](docs/BaseResponseBinaryAdditionalResponse.md)
 - [BaseResponseBinaryDetailsResponse](docs/BaseResponseBinaryDetailsResponse.md)
 - [BaseResponseBinaryExternalsResponse](docs/BaseResponseBinaryExternalsResponse.md)
 - [BaseResponseBinarySearchResponse](docs/BaseResponseBinarySearchResponse.md)
 - [BaseResponseBool](docs/BaseResponseBool.md)
 - [BaseResponseCalleesCallerFunctionsResponse](docs/BaseResponseCalleesCallerFunctionsResponse.md)
 - [BaseResponseCapabilities](docs/BaseResponseCapabilities.md)
 - [BaseResponseCapabilitiesAgentResponse](docs/BaseResponseCapabilitiesAgentResponse.md)
 - [BaseResponseChildBinariesResponse](docs/BaseResponseChildBinariesResponse.md)
 - [BaseResponseCollectionBinariesUpdateResponse](docs/BaseResponseCollectionBinariesUpdateResponse.md)
 - [BaseResponseCollectionResponse](docs/BaseResponseCollectionResponse.md)
 - [BaseResponseCollectionSearchResponse](docs/BaseResponseCollectionSearchResponse.md)
 - [BaseResponseCollectionTagsUpdateResponse](docs/BaseResponseCollectionTagsUpdateResponse.md)
 - [BaseResponseCommentResponse](docs/BaseResponseCommentResponse.md)
 - [BaseResponseConfigResponse](docs/BaseResponseConfigResponse.md)
 - [BaseResponseDict](docs/BaseResponseDict.md)
 - [BaseResponseFunctionBlocksResponse](docs/BaseResponseFunctionBlocksResponse.md)
 - [BaseResponseFunctionCapabilityResponse](docs/BaseResponseFunctionCapabilityResponse.md)
 - [BaseResponseFunctionSearchResponse](docs/BaseResponseFunctionSearchResponse.md)
 - [BaseResponseFunctionsDetailResponse](docs/BaseResponseFunctionsDetailResponse.md)
 - [BaseResponseGetPublicUserResponse](docs/BaseResponseGetPublicUserResponse.md)
 - [BaseResponseListCalleesCallerFunctionsResponse](docs/BaseResponseListCalleesCallerFunctionsResponse.md)
 - [BaseResponseListCollectionResults](docs/BaseResponseListCollectionResults.md)
 - [BaseResponseListCommentResponse](docs/BaseResponseListCommentResponse.md)
 - [BaseResponseListDieMatch](docs/BaseResponseListDieMatch.md)
 - [BaseResponseListFunctionNameHistory](docs/BaseResponseListFunctionNameHistory.md)
 - [BaseResponseListUserActivityResponse](docs/BaseResponseListUserActivityResponse.md)
 - [BaseResponseLogs](docs/BaseResponseLogs.md)
 - [BaseResponseModelsResponse](docs/BaseResponseModelsResponse.md)
 - [BaseResponseParams](docs/BaseResponseParams.md)
 - [BaseResponseProtocolsAgentResponse](docs/BaseResponseProtocolsAgentResponse.md)
 - [BaseResponseQueuedWorkflowTaskResponse](docs/BaseResponseQueuedWorkflowTaskResponse.md)
 - [BaseResponseRecent](docs/BaseResponseRecent.md)
 - [BaseResponseRemediationAgentResponse](docs/BaseResponseRemediationAgentResponse.md)
 - [BaseResponseReportAnalysisResponse](docs/BaseResponseReportAnalysisResponse.md)
 - [BaseResponseSecretsAgentResponse](docs/BaseResponseSecretsAgentResponse.md)
 - [BaseResponseStatus](docs/BaseResponseStatus.md)
 - [BaseResponseTagSearchResponse](docs/BaseResponseTagSearchResponse.md)
 - [BaseResponseTaskStatusResponse](docs/BaseResponseTaskStatusResponse.md)
 - [BaseResponseTriageReportResponse](docs/BaseResponseTriageReportResponse.md)
 - [BaseResponseUnionGetAiDecompilationRatingResponseNoneType](docs/BaseResponseUnionGetAiDecompilationRatingResponseNoneType.md)
 - [BaseResponseUploadResponse](docs/BaseResponseUploadResponse.md)
 - [BaseResponseXrefResponse](docs/BaseResponseXrefResponse.md)
 - [Basic](docs/Basic.md)
 - [BatchBinaryMatchResult](docs/BatchBinaryMatchResult.md)
 - [BatchFunctionSignatureEntry](docs/BatchFunctionSignatureEntry.md)
 - [BatchMatchingOutputBody](docs/BatchMatchingOutputBody.md)
 - [BatchRenameInputBody](docs/BatchRenameInputBody.md)
 - [BatchRenameItem](docs/BatchRenameItem.md)
 - [BatchRenameOutputBody](docs/BatchRenameOutputBody.md)
 - [BinariesRelatedStatusResponse](docs/BinariesRelatedStatusResponse.md)
 - [Binary](docs/Binary.md)
 - [BinaryAdditionalDetailsDataResponse](docs/BinaryAdditionalDetailsDataResponse.md)
 - [BinaryAdditionalResponse](docs/BinaryAdditionalResponse.md)
 - [BinaryConfig](docs/BinaryConfig.md)
 - [BinaryDetailsResponse](docs/BinaryDetailsResponse.md)
 - [BinaryExportMetadata](docs/BinaryExportMetadata.md)
 - [BinaryExportResult](docs/BinaryExportResult.md)
 - [BinaryExternalsBody](docs/BinaryExternalsBody.md)
 - [BinaryExternalsResponse](docs/BinaryExternalsResponse.md)
 - [BinarySearchResponse](docs/BinarySearchResponse.md)
 - [BinarySearchResult](docs/BinarySearchResult.md)
 - [BinarySearchResultBody](docs/BinarySearchResultBody.md)
 - [BinaryTaskStatus](docs/BinaryTaskStatus.md)
 - [BitfieldDataType](docs/BitfieldDataType.md)
 - [BudgetBody](docs/BudgetBody.md)
 - [BulkAddTagsInputBody](docs/BulkAddTagsInputBody.md)
 - [BulkAddTagsOutputBody](docs/BulkAddTagsOutputBody.md)
 - [BulkAddTagsResultBody](docs/BulkAddTagsResultBody.md)
 - [BulkCreateUserResult](docs/BulkCreateUserResult.md)
 - [BulkCreateUsersOutputBody](docs/BulkCreateUsersOutputBody.md)
 - [BulkDeleteAnalysesInputBody](docs/BulkDeleteAnalysesInputBody.md)
 - [BulkDeleteAnalysesRequest](docs/BulkDeleteAnalysesRequest.md)
 - [BytesConstant](docs/BytesConstant.md)
 - [CallChain](docs/CallChain.md)
 - [CallChainEvidence](docs/CallChainEvidence.md)
 - [CallEdge](docs/CallEdge.md)
 - [CallEdgesOutputBody](docs/CallEdgesOutputBody.md)
 - [CalleeFunctionInfo](docs/CalleeFunctionInfo.md)
 - [CalleesCallerFunctionsResponse](docs/CalleesCallerFunctionsResponse.md)
 - [CallerFunctionInfo](docs/CallerFunctionInfo.md)
 - [CanonicalName](docs/CanonicalName.md)
 - [CanonicalizeNamesInputBody](docs/CanonicalizeNamesInputBody.md)
 - [CanonicalizeNamesOutputBody](docs/CanonicalizeNamesOutputBody.md)
 - [Capabilities](docs/Capabilities.md)
 - [CapabilitiesAgentResponse](docs/CapabilitiesAgentResponse.md)
 - [CapabilitiesOutputBody](docs/CapabilitiesOutputBody.md)
 - [CapabilitiesResult](docs/CapabilitiesResult.md)
 - [Capability](docs/Capability.md)
 - [CapabilityEntry](docs/CapabilityEntry.md)
 - [CapabilityImplementation](docs/CapabilityImplementation.md)
 - [ChangeTrialEndsAtInputBody](docs/ChangeTrialEndsAtInputBody.md)
 - [ChatDelta](docs/ChatDelta.md)
 - [ChatMessageData](docs/ChatMessageData.md)
 - [ChatMessageEvent](docs/ChatMessageEvent.md)
 - [ChatRunData](docs/ChatRunData.md)
 - [ChatRunEvent](docs/ChatRunEvent.md)
 - [ChatToolCallData](docs/ChatToolCallData.md)
 - [ChatToolCallEvent](docs/ChatToolCallEvent.md)
 - [ChatToolConfirmationData](docs/ChatToolConfirmationData.md)
 - [ChatToolConfirmationEvent](docs/ChatToolConfirmationEvent.md)
 - [ChatToolResultData](docs/ChatToolResultData.md)
 - [ChatToolResultEvent](docs/ChatToolResultEvent.md)
 - [ChildBinariesResponse](docs/ChildBinariesResponse.md)
 - [CodeSignatureModel](docs/CodeSignatureModel.md)
 - [CollectionBinariesUpdateRequest](docs/CollectionBinariesUpdateRequest.md)
 - [CollectionBinariesUpdateResponse](docs/CollectionBinariesUpdateResponse.md)
 - [CollectionBinaryResponse](docs/CollectionBinaryResponse.md)
 - [CollectionCreateRequest](docs/CollectionCreateRequest.md)
 - [CollectionListItem](docs/CollectionListItem.md)
 - [CollectionListItemBody](docs/CollectionListItemBody.md)
 - [CollectionResponse](docs/CollectionResponse.md)
 - [CollectionResponseBinariesInner](docs/CollectionResponseBinariesInner.md)
 - [CollectionScope](docs/CollectionScope.md)
 - [CollectionSearchResponse](docs/CollectionSearchResponse.md)
 - [CollectionSearchResult](docs/CollectionSearchResult.md)
 - [CollectionTagsUpdateRequest](docs/CollectionTagsUpdateRequest.md)
 - [CollectionTagsUpdateResponse](docs/CollectionTagsUpdateResponse.md)
 - [CollectionUpdateRequest](docs/CollectionUpdateRequest.md)
 - [CommentBase](docs/CommentBase.md)
 - [CommentResponse](docs/CommentResponse.md)
 - [CommentUpdateRequest](docs/CommentUpdateRequest.md)
 - [CommentsData](docs/CommentsData.md)
 - [Config](docs/Config.md)
 - [ConfigResponse](docs/ConfigResponse.md)
 - [ConfirmToolInputBody](docs/ConfirmToolInputBody.md)
 - [Connection](docs/Connection.md)
 - [ConsoleOutputEntry](docs/ConsoleOutputEntry.md)
 - [Context](docs/Context.md)
 - [ContextCompactedData](docs/ContextCompactedData.md)
 - [Conversation](docs/Conversation.md)
 - [ConversationBody](docs/ConversationBody.md)
 - [ConversationContext](docs/ConversationContext.md)
 - [ConversationWithEvents](docs/ConversationWithEvents.md)
 - [CopyFunctionSignaturesInputBody](docs/CopyFunctionSignaturesInputBody.md)
 - [CopyFunctionSignaturesOutputBody](docs/CopyFunctionSignaturesOutputBody.md)
 - [CopySignatureItem](docs/CopySignatureItem.md)
 - [CreateAIDecompOutputBody](docs/CreateAIDecompOutputBody.md)
 - [CreateAnalysisDataTypesInputBody](docs/CreateAnalysisDataTypesInputBody.md)
 - [CreateArrayDataType](docs/CreateArrayDataType.md)
 - [CreateBaseDataType](docs/CreateBaseDataType.md)
 - [CreateBitfieldDataType](docs/CreateBitfieldDataType.md)
 - [CreateCheckoutSessionInputBody](docs/CreateCheckoutSessionInputBody.md)
 - [CreateCollectionInputBody](docs/CreateCollectionInputBody.md)
 - [CreateCollectionOutputBody](docs/CreateCollectionOutputBody.md)
 - [CreateConversationInputBody](docs/CreateConversationInputBody.md)
 - [CreateConversationRequest](docs/CreateConversationRequest.md)
 - [CreateDataTypeEntry](docs/CreateDataTypeEntry.md)
 - [CreateEnumDataType](docs/CreateEnumDataType.md)
 - [CreateFunctionDataType](docs/CreateFunctionDataType.md)
 - [CreateFunctionGroupInputBody](docs/CreateFunctionGroupInputBody.md)
 - [CreateGroupInputBody](docs/CreateGroupInputBody.md)
 - [CreateIdentityInputBody](docs/CreateIdentityInputBody.md)
 - [CreateInvestigationInputBody](docs/CreateInvestigationInputBody.md)
 - [CreateIssuerInputBody](docs/CreateIssuerInputBody.md)
 - [CreateMetadata](docs/CreateMetadata.md)
 - [CreateOrganisationInputBody](docs/CreateOrganisationInputBody.md)
 - [CreatePointerDataType](docs/CreatePointerDataType.md)
 - [CreatePortalSessionInputBody](docs/CreatePortalSessionInputBody.md)
 - [CreateRequest](docs/CreateRequest.md)
 - [CreateResult](docs/CreateResult.md)
 - [CreateSecretStoreInputBody](docs/CreateSecretStoreInputBody.md)
 - [CreateStructDataType](docs/CreateStructDataType.md)
 - [CreateTeamInputBody](docs/CreateTeamInputBody.md)
 - [CreateTypedefDataType](docs/CreateTypedefDataType.md)
 - [CreateURLRequest](docs/CreateURLRequest.md)
 - [CreateURLResponse](docs/CreateURLResponse.md)
 - [CreateUnionDataType](docs/CreateUnionDataType.md)
 - [CreateUnknownDataType](docs/CreateUnknownDataType.md)
 - [CreateUserInputBody](docs/CreateUserInputBody.md)
 - [CreditTransactionBody](docs/CreditTransactionBody.md)
 - [CryptoCall](docs/CryptoCall.md)
 - [CryptoDirectMatch](docs/CryptoDirectMatch.md)
 - [CryptoExplainMetadata](docs/CryptoExplainMetadata.md)
 - [CryptoExplainResult](docs/CryptoExplainResult.md)
 - [CryptoExplainedFunction](docs/CryptoExplainedFunction.md)
 - [CryptoFinding](docs/CryptoFinding.md)
 - [CryptoScanMetadata](docs/CryptoScanMetadata.md)
 - [CryptoScanResult](docs/CryptoScanResult.md)
 - [CryptoVerification](docs/CryptoVerification.md)
 - [CurrentUser](docs/CurrentUser.md)
 - [DailyAnalysesCountOutputBody](docs/DailyAnalysesCountOutputBody.md)
 - [DailyCountBody](docs/DailyCountBody.md)
 - [DataTypeEntry](docs/DataTypeEntry.md)
 - [DataTypeEnumValueEntry](docs/DataTypeEnumValueEntry.md)
 - [DataTypeFunctionEntry](docs/DataTypeFunctionEntry.md)
 - [DataTypeFunctionParameterEntry](docs/DataTypeFunctionParameterEntry.md)
 - [DataTypeMemberEntry](docs/DataTypeMemberEntry.md)
 - [DataTypeVersion](docs/DataTypeVersion.md)
 - [DecompFailedEvent](docs/DecompFailedEvent.md)
 - [DecompFinishedEvent](docs/DecompFinishedEvent.md)
 - [DecompilationCommentContext](docs/DecompilationCommentContext.md)
 - [DecompilationData](docs/DecompilationData.md)
 - [DecompilerSummary](docs/DecompilerSummary.md)
 - [DecompilerSummaryEvidence](docs/DecompilerSummaryEvidence.md)
 - [DeleteMeBody](docs/DeleteMeBody.md)
 - [DieMatch](docs/DieMatch.md)
 - [DisassemblyOutputBody](docs/DisassemblyOutputBody.md)
 - [DisassemblySummaryEvidence](docs/DisassemblySummaryEvidence.md)
 - [Display](docs/Display.md)
 - [DnsQuery](docs/DnsQuery.md)
 - [DrakvufFileMetadata](docs/DrakvufFileMetadata.md)
 - [DynamicExecutionMetadata](docs/DynamicExecutionMetadata.md)
 - [DynamicExecutionResult](docs/DynamicExecutionResult.md)
 - [DynamicExecutionRun](docs/DynamicExecutionRun.md)
 - [DynamicExecutionRunConfig](docs/DynamicExecutionRunConfig.md)
 - [DynamicExecutionStatus](docs/DynamicExecutionStatus.md)
 - [DynamicExecutionSummary](docs/DynamicExecutionSummary.md)
 - [DynamicExecutionSummaryMetadata](docs/DynamicExecutionSummaryMetadata.md)
 - [DynamicExecutionSummaryResult](docs/DynamicExecutionSummaryResult.md)
 - [ELFImportModel](docs/ELFImportModel.md)
 - [ELFModel](docs/ELFModel.md)
 - [ELFRelocation](docs/ELFRelocation.md)
 - [ELFSection](docs/ELFSection.md)
 - [ELFSecurity](docs/ELFSecurity.md)
 - [ELFSegment](docs/ELFSegment.md)
 - [ELFSymbol](docs/ELFSymbol.md)
 - [ElfDynamicEntry](docs/ElfDynamicEntry.md)
 - [Endianness](docs/Endianness.md)
 - [EntityRef](docs/EntityRef.md)
 - [EntityUpdate](docs/EntityUpdate.md)
 - [EntrypointModel](docs/EntrypointModel.md)
 - [EnumDataType](docs/EnumDataType.md)
 - [EnumDefinition](docs/EnumDefinition.md)
 - [ErrorBody](docs/ErrorBody.md)
 - [ErrorMessage](docs/ErrorMessage.md)
 - [ErrorModel](docs/ErrorModel.md)
 - [Event](docs/Event.md)
 - [EventAGENTRUNUPDATE](docs/EventAGENTRUNUPDATE.md)
 - [EventActorBody](docs/EventActorBody.md)
 - [EventAttemptFailed](docs/EventAttemptFailed.md)
 - [EventAttemptStarted](docs/EventAttemptStarted.md)
 - [EventCONTEXTCOMPACTED](docs/EventCONTEXTCOMPACTED.md)
 - [EventData](docs/EventData.md)
 - [EventDecompFailed](docs/EventDecompFailed.md)
 - [EventDecompFinished](docs/EventDecompFinished.md)
 - [EventMessage](docs/EventMessage.md)
 - [EventNamesFinished](docs/EventNamesFinished.md)
 - [EventProse](docs/EventProse.md)
 - [EventRUNCANCELLED](docs/EventRUNCANCELLED.md)
 - [EventRUNERROR](docs/EventRUNERROR.md)
 - [EventRUNFINISHED](docs/EventRUNFINISHED.md)
 - [EventRUNSTARTED](docs/EventRUNSTARTED.md)
 - [EventRenameApplied](docs/EventRenameApplied.md)
 - [EventSTEPFINISHED](docs/EventSTEPFINISHED.md)
 - [EventSTEPSTARTED](docs/EventSTEPSTARTED.md)
 - [EventSourceDelta](docs/EventSourceDelta.md)
 - [EventSourceReset](docs/EventSourceReset.md)
 - [EventTEXTMESSAGECONTENT](docs/EventTEXTMESSAGECONTENT.md)
 - [EventTEXTMESSAGEEND](docs/EventTEXTMESSAGEEND.md)
 - [EventTEXTMESSAGESTART](docs/EventTEXTMESSAGESTART.md)
 - [EventTITLEUPDATED](docs/EventTITLEUPDATED.md)
 - [EventTOOLCALLARGSDELTA](docs/EventTOOLCALLARGSDELTA.md)
 - [EventTOOLCALLEND](docs/EventTOOLCALLEND.md)
 - [EventTOOLCALLPROGRESS](docs/EventTOOLCALLPROGRESS.md)
 - [EventTOOLCALLRESULT](docs/EventTOOLCALLRESULT.md)
 - [EventTOOLCALLSTART](docs/EventTOOLCALLSTART.md)
 - [EventTOOLCONFIRMATIONANSWERED](docs/EventTOOLCONFIRMATIONANSWERED.md)
 - [EventTOOLCONFIRMATIONREQUIRED](docs/EventTOOLCONFIRMATIONREQUIRED.md)
 - [EventTypesApplied](docs/EventTypesApplied.md)
 - [EventTypesSuggested](docs/EventTypesSuggested.md)
 - [EventWarning](docs/EventWarning.md)
 - [EvidenceAddedEvent](docs/EvidenceAddedEvent.md)
 - [EvidenceAnalysisAttachedEvent](docs/EvidenceAnalysisAttachedEvent.md)
 - [EvidenceBody](docs/EvidenceBody.md)
 - [EvidenceEffect](docs/EvidenceEffect.md)
 - [EvidenceExtractionChangedData](docs/EvidenceExtractionChangedData.md)
 - [EvidenceExtractionChangedEvent](docs/EvidenceExtractionChangedEvent.md)
 - [EvidenceRemovedEvent](docs/EvidenceRemovedEvent.md)
 - [EvidenceRenamedData](docs/EvidenceRenamedData.md)
 - [EvidenceRenamedEvent](docs/EvidenceRenamedEvent.md)
 - [EvidenceSandboxConfig](docs/EvidenceSandboxConfig.md)
 - [EvidenceStrength](docs/EvidenceStrength.md)
 - [Example](docs/Example.md)
 - [ExecutionCall](docs/ExecutionCall.md)
 - [ExecutionDirectMatch](docs/ExecutionDirectMatch.md)
 - [ExecutionExplainMetadata](docs/ExecutionExplainMetadata.md)
 - [ExecutionExplainResult](docs/ExecutionExplainResult.md)
 - [ExecutionExplainedFunction](docs/ExecutionExplainedFunction.md)
 - [ExecutionFinding](docs/ExecutionFinding.md)
 - [ExecutionScanMetadata](docs/ExecutionScanMetadata.md)
 - [ExecutionScanResult](docs/ExecutionScanResult.md)
 - [ExecutionVerification](docs/ExecutionVerification.md)
 - [ExportModel](docs/ExportModel.md)
 - [ExtractEvidenceInputBody](docs/ExtractEvidenceInputBody.md)
 - [ExtractedBinary](docs/ExtractedBinary.md)
 - [ExtractedURL](docs/ExtractedURL.md)
 - [ExtractionFailure](docs/ExtractionFailure.md)
 - [FeedbackOutputBody](docs/FeedbackOutputBody.md)
 - [FeedbackSubmission](docs/FeedbackSubmission.md)
 - [FileActivityEntry](docs/FileActivityEntry.md)
 - [FileFormat](docs/FileFormat.md)
 - [FileHashes](docs/FileHashes.md)
 - [FileMetadata](docs/FileMetadata.md)
 - [FilesystemAnalyseMetadata](docs/FilesystemAnalyseMetadata.md)
 - [FilesystemAnalyseResult](docs/FilesystemAnalyseResult.md)
 - [FilesystemCall](docs/FilesystemCall.md)
 - [FilesystemDirectMatch](docs/FilesystemDirectMatch.md)
 - [FilesystemExplainedFunction](docs/FilesystemExplainedFunction.md)
 - [FilesystemFinding](docs/FilesystemFinding.md)
 - [FilesystemScanMetadata](docs/FilesystemScanMetadata.md)
 - [FilesystemScanResult](docs/FilesystemScanResult.md)
 - [FilesystemVerification](docs/FilesystemVerification.md)
 - [Filters](docs/Filters.md)
 - [Finding](docs/Finding.md)
 - [FindingAddedData](docs/FindingAddedData.md)
 - [FindingAddedEvent](docs/FindingAddedEvent.md)
 - [FindingBody](docs/FindingBody.md)
 - [FindingCountsBody](docs/FindingCountsBody.md)
 - [FindingEvidenceInner](docs/FindingEvidenceInner.md)
 - [FormFile](docs/FormFile.md)
 - [FunctionBlockDestinationResponse](docs/FunctionBlockDestinationResponse.md)
 - [FunctionBlockResponse](docs/FunctionBlockResponse.md)
 - [FunctionBlocksResponse](docs/FunctionBlocksResponse.md)
 - [FunctionBoundary](docs/FunctionBoundary.md)
 - [FunctionCallEdges](docs/FunctionCallEdges.md)
 - [FunctionCapabilityResponse](docs/FunctionCapabilityResponse.md)
 - [FunctionDataType](docs/FunctionDataType.md)
 - [FunctionDetailsOutputBody](docs/FunctionDetailsOutputBody.md)
 - [FunctionGlobalVariable](docs/FunctionGlobalVariable.md)
 - [FunctionGroupBody](docs/FunctionGroupBody.md)
 - [FunctionGroupFunctionsInputBody](docs/FunctionGroupFunctionsInputBody.md)
 - [FunctionGroupMemberBody](docs/FunctionGroupMemberBody.md)
 - [FunctionListItem](docs/FunctionListItem.md)
 - [FunctionLocalVariableResponse](docs/FunctionLocalVariableResponse.md)
 - [FunctionMapping](docs/FunctionMapping.md)
 - [FunctionMatch](docs/FunctionMatch.md)
 - [FunctionNameHistory](docs/FunctionNameHistory.md)
 - [FunctionParamResponse](docs/FunctionParamResponse.md)
 - [FunctionRename](docs/FunctionRename.md)
 - [FunctionRenameMap](docs/FunctionRenameMap.md)
 - [FunctionSearchResponse](docs/FunctionSearchResponse.md)
 - [FunctionSearchResult](docs/FunctionSearchResult.md)
 - [FunctionSearchResultBody](docs/FunctionSearchResultBody.md)
 - [FunctionSignatureBody](docs/FunctionSignatureBody.md)
 - [FunctionSignatureEntry](docs/FunctionSignatureEntry.md)
 - [FunctionSignatureVersion](docs/FunctionSignatureVersion.md)
 - [FunctionSimilarity](docs/FunctionSimilarity.md)
 - [FunctionSimilarityEvidence](docs/FunctionSimilarityEvidence.md)
 - [FunctionSourceType](docs/FunctionSourceType.md)
 - [FunctionStringItem](docs/FunctionStringItem.md)
 - [FunctionTypeDefinition](docs/FunctionTypeDefinition.md)
 - [FunctionUsage](docs/FunctionUsage.md)
 - [FunctionsDetailResponse](docs/FunctionsDetailResponse.md)
 - [FunctionsListRename](docs/FunctionsListRename.md)
 - [FunctionsProgressOutputBody](docs/FunctionsProgressOutputBody.md)
 - [GeneratePDFOutputBody](docs/GeneratePDFOutputBody.md)
 - [GetAPIKeysOutputBody](docs/GetAPIKeysOutputBody.md)
 - [GetAdditionalDetailsOutputBody](docs/GetAdditionalDetailsOutputBody.md)
 - [GetAdditionalDetailsStatusOutputBody](docs/GetAdditionalDetailsStatusOutputBody.md)
 - [GetAiDecompilationRatingResponse](docs/GetAiDecompilationRatingResponse.md)
 - [GetAnalysisLogsOutputBody](docs/GetAnalysisLogsOutputBody.md)
 - [GetAnalysisStringsStatusOutputBody](docs/GetAnalysisStringsStatusOutputBody.md)
 - [GetBinaryExternalsOutputBody](docs/GetBinaryExternalsOutputBody.md)
 - [GetCollectionOutputBody](docs/GetCollectionOutputBody.md)
 - [GetConfigOutputBody](docs/GetConfigOutputBody.md)
 - [GetCreditEstimatesOutputBody](docs/GetCreditEstimatesOutputBody.md)
 - [GetDataTypeHistoryBody](docs/GetDataTypeHistoryBody.md)
 - [GetDieInfoOutputBody](docs/GetDieInfoOutputBody.md)
 - [GetFindingOutputBody](docs/GetFindingOutputBody.md)
 - [GetFunctionGroupOutputBody](docs/GetFunctionGroupOutputBody.md)
 - [GetFunctionMapsOutputBody](docs/GetFunctionMapsOutputBody.md)
 - [GetFunctionSignatureHistoryBody](docs/GetFunctionSignatureHistoryBody.md)
 - [GetGlobalHistoryOutputBody](docs/GetGlobalHistoryOutputBody.md)
 - [GetInvestigationOutputBody](docs/GetInvestigationOutputBody.md)
 - [GetMatchesOutputBody](docs/GetMatchesOutputBody.md)
 - [GetMatchesStatusOutputBody](docs/GetMatchesStatusOutputBody.md)
 - [GetModelsOutputBody](docs/GetModelsOutputBody.md)
 - [GetProductsOutputBody](docs/GetProductsOutputBody.md)
 - [GetPublicUserOutputBody](docs/GetPublicUserOutputBody.md)
 - [GetPublicUserResponse](docs/GetPublicUserResponse.md)
 - [GetRelatedBinariesOutputBody](docs/GetRelatedBinariesOutputBody.md)
 - [GetRelatedStatusOutputBody](docs/GetRelatedStatusOutputBody.md)
 - [GetSubscriptionOutputBody](docs/GetSubscriptionOutputBody.md)
 - [GetTokensResponse](docs/GetTokensResponse.md)
 - [GetUserActivityOutputBody](docs/GetUserActivityOutputBody.md)
 - [GlobalVariable](docs/GlobalVariable.md)
 - [GlobalVariableVersion](docs/GlobalVariableVersion.md)
 - [GrantAccessInputBody](docs/GrantAccessInputBody.md)
 - [HardcodedSecretEvidence](docs/HardcodedSecretEvidence.md)
 - [HistoryActor](docs/HistoryActor.md)
 - [HistoryEntry](docs/HistoryEntry.md)
 - [HttpRequest](docs/HttpRequest.md)
 - [IOC](docs/IOC.md)
 - [ISA](docs/ISA.md)
 - [IconModel](docs/IconModel.md)
 - [ImportDynamicExecutionFileOutputBody](docs/ImportDynamicExecutionFileOutputBody.md)
 - [ImportModel](docs/ImportModel.md)
 - [ImportedAPICallEvidence](docs/ImportedAPICallEvidence.md)
 - [ImportedApi](docs/ImportedApi.md)
 - [ImportedApiCall](docs/ImportedApiCall.md)
 - [ImportedFunctionCallerEntry](docs/ImportedFunctionCallerEntry.md)
 - [ImportedFunctionDetailOutputBody](docs/ImportedFunctionDetailOutputBody.md)
 - [ImportedFunctionEntry](docs/ImportedFunctionEntry.md)
 - [IndirectCallSite](docs/IndirectCallSite.md)
 - [IndirectCallSitesOutputBody](docs/IndirectCallSitesOutputBody.md)
 - [InlineComment](docs/InlineComment.md)
 - [InputBody](docs/InputBody.md)
 - [InsertAnalysisLogRequest](docs/InsertAnalysisLogRequest.md)
 - [InvestigationBody](docs/InvestigationBody.md)
 - [InvestigationCaseTypeChangedData](docs/InvestigationCaseTypeChangedData.md)
 - [InvestigationCaseTypeChangedEvent](docs/InvestigationCaseTypeChangedEvent.md)
 - [InvestigationCreatedData](docs/InvestigationCreatedData.md)
 - [InvestigationCreatedEvent](docs/InvestigationCreatedEvent.md)
 - [InvestigationEventItem](docs/InvestigationEventItem.md)
 - [InvestigationExportMetadata](docs/InvestigationExportMetadata.md)
 - [InvestigationExportResult](docs/InvestigationExportResult.md)
 - [InvestigationListItemBody](docs/InvestigationListItemBody.md)
 - [InvestigationNameChangedData](docs/InvestigationNameChangedData.md)
 - [InvestigationNameChangedEvent](docs/InvestigationNameChangedEvent.md)
 - [InvestigationScopeChangedData](docs/InvestigationScopeChangedData.md)
 - [InvestigationScopeChangedEvent](docs/InvestigationScopeChangedEvent.md)
 - [InvestigationSeverityChangedData](docs/InvestigationSeverityChangedData.md)
 - [InvestigationSeverityChangedEvent](docs/InvestigationSeverityChangedEvent.md)
 - [InvestigationStatusChangedData](docs/InvestigationStatusChangedData.md)
 - [InvestigationStatusChangedEvent](docs/InvestigationStatusChangedEvent.md)
 - [InviteUserInputBody](docs/InviteUserInputBody.md)
 - [IssuerAllowedDomain](docs/IssuerAllowedDomain.md)
 - [KnownConstantEvidence](docs/KnownConstantEvidence.md)
 - [Library](docs/Library.md)
 - [LineAttributionsData](docs/LineAttributionsData.md)
 - [ListAccessRulesOutputBody](docs/ListAccessRulesOutputBody.md)
 - [ListAgentRunsOutputBody](docs/ListAgentRunsOutputBody.md)
 - [ListAllAnalysesOutputBody](docs/ListAllAnalysesOutputBody.md)
 - [ListAnalysesOutputBody](docs/ListAnalysesOutputBody.md)
 - [ListAnalysisDataTypesOutputBody](docs/ListAnalysisDataTypesOutputBody.md)
 - [ListAnalysisFunctionsOutputBody](docs/ListAnalysisFunctionsOutputBody.md)
 - [ListAnalysisGlobalsOutputBody](docs/ListAnalysisGlobalsOutputBody.md)
 - [ListAnalysisStringsOutputBody](docs/ListAnalysisStringsOutputBody.md)
 - [ListArchiveContentsOutputBody](docs/ListArchiveContentsOutputBody.md)
 - [ListCollectionResults](docs/ListCollectionResults.md)
 - [ListCollectionsOutputBody](docs/ListCollectionsOutputBody.md)
 - [ListConversationsOutputBody](docs/ListConversationsOutputBody.md)
 - [ListDataTypeFunctionsBody](docs/ListDataTypeFunctionsBody.md)
 - [ListDynamicExecutionRunsOutputBody](docs/ListDynamicExecutionRunsOutputBody.md)
 - [ListEventsOutputBody](docs/ListEventsOutputBody.md)
 - [ListEvidenceOutputBody](docs/ListEvidenceOutputBody.md)
 - [ListExampleAnalysesOutputBody](docs/ListExampleAnalysesOutputBody.md)
 - [ListFindingsOutputBody](docs/ListFindingsOutputBody.md)
 - [ListFunctionGlobalsOutputBody](docs/ListFunctionGlobalsOutputBody.md)
 - [ListFunctionGroupsOutputBody](docs/ListFunctionGroupsOutputBody.md)
 - [ListFunctionSignaturesOutputBody](docs/ListFunctionSignaturesOutputBody.md)
 - [ListFunctionStringsOutputBody](docs/ListFunctionStringsOutputBody.md)
 - [ListGlobalFunctionsOutputBody](docs/ListGlobalFunctionsOutputBody.md)
 - [ListIOCsOutputBody](docs/ListIOCsOutputBody.md)
 - [ListImportedFunctionsOutputBody](docs/ListImportedFunctionsOutputBody.md)
 - [ListInvestigationsOutputBody](docs/ListInvestigationsOutputBody.md)
 - [ListLibrariesOutputBody](docs/ListLibrariesOutputBody.md)
 - [ListMalwareFamiliesOutputBody](docs/ListMalwareFamiliesOutputBody.md)
 - [ListOperationPrerequisitesOutputBody](docs/ListOperationPrerequisitesOutputBody.md)
 - [ListPrincipalsOutputBody](docs/ListPrincipalsOutputBody.md)
 - [ListPublicUsersOutputBody](docs/ListPublicUsersOutputBody.md)
 - [ListSecretStoreOutputBody](docs/ListSecretStoreOutputBody.md)
 - [ListSpendOutputBody](docs/ListSpendOutputBody.md)
 - [ListTeamsOutputBody](docs/ListTeamsOutputBody.md)
 - [ListTopFamiliesOutputBody](docs/ListTopFamiliesOutputBody.md)
 - [ListTopLibrariesOutputBody](docs/ListTopLibrariesOutputBody.md)
 - [ListTrialsOutputBody](docs/ListTrialsOutputBody.md)
 - [ListUserCreditTransactionsOutputBody](docs/ListUserCreditTransactionsOutputBody.md)
 - [ListUsersOutputBody](docs/ListUsersOutputBody.md)
 - [ListedTeam](docs/ListedTeam.md)
 - [LiveMessage](docs/LiveMessage.md)
 - [LocationOutputBody](docs/LocationOutputBody.md)
 - [Logs](docs/Logs.md)
 - [LookupAnalysisByBinaryIDOutputBody](docs/LookupAnalysisByBinaryIDOutputBody.md)
 - [MITRETechnique](docs/MITRETechnique.md)
 - [MalwareFamily](docs/MalwareFamily.md)
 - [MatchFilters](docs/MatchFilters.md)
 - [MatchedFunction](docs/MatchedFunction.md)
 - [MemdumpEntry](docs/MemdumpEntry.md)
 - [MessageBody](docs/MessageBody.md)
 - [Meta](docs/Meta.md)
 - [MetaModel](docs/MetaModel.md)
 - [Metadata](docs/Metadata.md)
 - [ModelInterpretation](docs/ModelInterpretation.md)
 - [ModelInterpretationEvidence](docs/ModelInterpretationEvidence.md)
 - [ModelName](docs/ModelName.md)
 - [ModelsResponse](docs/ModelsResponse.md)
 - [ModuleLoadEntry](docs/ModuleLoadEntry.md)
 - [MutexEntry](docs/MutexEntry.md)
 - [NameConfidence](docs/NameConfidence.md)
 - [NameSourceType](docs/NameSourceType.md)
 - [NamesFinishedEvent](docs/NamesFinishedEvent.md)
 - [NetworkActivity](docs/NetworkActivity.md)
 - [NetworkingCall](docs/NetworkingCall.md)
 - [NetworkingDirectMatch](docs/NetworkingDirectMatch.md)
 - [NetworkingExplainMetadata](docs/NetworkingExplainMetadata.md)
 - [NetworkingExplainResult](docs/NetworkingExplainResult.md)
 - [NetworkingExplainedFunction](docs/NetworkingExplainedFunction.md)
 - [NetworkingFinding](docs/NetworkingFinding.md)
 - [NetworkingScanMetadata](docs/NetworkingScanMetadata.md)
 - [NetworkingScanResult](docs/NetworkingScanResult.md)
 - [NetworkingVerification](docs/NetworkingVerification.md)
 - [OIDCCallbackInputBody](docs/OIDCCallbackInputBody.md)
 - [OperandXref](docs/OperandXref.md)
 - [OperationBinaryExportMetadataBinaryExportResult](docs/OperationBinaryExportMetadataBinaryExportResult.md)
 - [OperationCostBody](docs/OperationCostBody.md)
 - [OperationCreateMetadataCreateResult](docs/OperationCreateMetadataCreateResult.md)
 - [OperationCryptoExplainMetadataCryptoExplainResult](docs/OperationCryptoExplainMetadataCryptoExplainResult.md)
 - [OperationCryptoScanMetadataCryptoScanResult](docs/OperationCryptoScanMetadataCryptoScanResult.md)
 - [OperationDynamicExecutionMetadataDynamicExecutionResult](docs/OperationDynamicExecutionMetadataDynamicExecutionResult.md)
 - [OperationDynamicExecutionSummaryMetadataDynamicExecutionSummaryResult](docs/OperationDynamicExecutionSummaryMetadataDynamicExecutionSummaryResult.md)
 - [OperationExecutionExplainMetadataExecutionExplainResult](docs/OperationExecutionExplainMetadataExecutionExplainResult.md)
 - [OperationExecutionScanMetadataExecutionScanResult](docs/OperationExecutionScanMetadataExecutionScanResult.md)
 - [OperationFilesystemAnalyseMetadataFilesystemAnalyseResult](docs/OperationFilesystemAnalyseMetadataFilesystemAnalyseResult.md)
 - [OperationFilesystemScanMetadataFilesystemScanResult](docs/OperationFilesystemScanMetadataFilesystemScanResult.md)
 - [OperationInvestigationExportMetadataInvestigationExportResult](docs/OperationInvestigationExportMetadataInvestigationExportResult.md)
 - [OperationMetadataCapabilitiesResult](docs/OperationMetadataCapabilitiesResult.md)
 - [OperationMetadataRemediationResult](docs/OperationMetadataRemediationResult.md)
 - [OperationMetadataReportResult](docs/OperationMetadataReportResult.md)
 - [OperationMetadataThreatReportResult](docs/OperationMetadataThreatReportResult.md)
 - [OperationMetadataTriageResult](docs/OperationMetadataTriageResult.md)
 - [OperationNetworkingExplainMetadataNetworkingExplainResult](docs/OperationNetworkingExplainMetadataNetworkingExplainResult.md)
 - [OperationNetworkingScanMetadataNetworkingScanResult](docs/OperationNetworkingScanMetadataNetworkingScanResult.md)
 - [OperationPrerequisitesBody](docs/OperationPrerequisitesBody.md)
 - [OperationRenameUnnamedFunctionsMetadataRenameUnnamedFunctionsResult](docs/OperationRenameUnnamedFunctionsMetadataRenameUnnamedFunctionsResult.md)
 - [OperationSecurityScanMetadataSecurityScanResult](docs/OperationSecurityScanMetadataSecurityScanResult.md)
 - [OperationVirusTotalScanMetadataVirusTotalScanResult](docs/OperationVirusTotalScanMetadataVirusTotalScanResult.md)
 - [OperationWorkflowProgressResultBody](docs/OperationWorkflowProgressResultBody.md)
 - [Order](docs/Order.md)
 - [Organisation](docs/Organisation.md)
 - [OrganisationGroup](docs/OrganisationGroup.md)
 - [OrganisationIssuer](docs/OrganisationIssuer.md)
 - [OrganisationOwner](docs/OrganisationOwner.md)
 - [PDBDebugModel](docs/PDBDebugModel.md)
 - [PEModel](docs/PEModel.md)
 - [PaginationModel](docs/PaginationModel.md)
 - [Params](docs/Params.md)
 - [PasswordResetInputBody](docs/PasswordResetInputBody.md)
 - [PatchCollectionBinariesInputBody](docs/PatchCollectionBinariesInputBody.md)
 - [PatchCollectionBinariesOutputBody](docs/PatchCollectionBinariesOutputBody.md)
 - [PatchCollectionInputBody](docs/PatchCollectionInputBody.md)
 - [PatchCollectionOutputBody](docs/PatchCollectionOutputBody.md)
 - [PatchCollectionTagsInputBody](docs/PatchCollectionTagsInputBody.md)
 - [PatchCollectionTagsOutputBody](docs/PatchCollectionTagsOutputBody.md)
 - [PatchCommentBody](docs/PatchCommentBody.md)
 - [PatchEvidenceInputBody](docs/PatchEvidenceInputBody.md)
 - [PatchInvestigationInputBody](docs/PatchInvestigationInputBody.md)
 - [PcapBodyInfo](docs/PcapBodyInfo.md)
 - [Permissions](docs/Permissions.md)
 - [Platform](docs/Platform.md)
 - [PointerDataType](docs/PointerDataType.md)
 - [PointerDefinition](docs/PointerDefinition.md)
 - [PriceOutput](docs/PriceOutput.md)
 - [PriceSummary](docs/PriceSummary.md)
 - [PrincipalBody](docs/PrincipalBody.md)
 - [ProcessActivityEntry](docs/ProcessActivityEntry.md)
 - [ProcessMemdumps](docs/ProcessMemdumps.md)
 - [ProcessNode](docs/ProcessNode.md)
 - [ProcessTree](docs/ProcessTree.md)
 - [ProductOutput](docs/ProductOutput.md)
 - [ProductSummary](docs/ProductSummary.md)
 - [ProgressMessage](docs/ProgressMessage.md)
 - [ProgressPass](docs/ProgressPass.md)
 - [ProseEvent](docs/ProseEvent.md)
 - [ProtocolsAgentResponse](docs/ProtocolsAgentResponse.md)
 - [PublicTeamBody](docs/PublicTeamBody.md)
 - [PublicUserBody](docs/PublicUserBody.md)
 - [QueuedWorkflowTaskResponse](docs/QueuedWorkflowTaskResponse.md)
 - [RatingOutputBody](docs/RatingOutputBody.md)
 - [Recent](docs/Recent.md)
 - [RecordedFeedback](docs/RecordedFeedback.md)
 - [ReferencedConstant](docs/ReferencedConstant.md)
 - [ReferencedConstantEvidence](docs/ReferencedConstantEvidence.md)
 - [RefreshBody](docs/RefreshBody.md)
 - [RegenerateOutputBody](docs/RegenerateOutputBody.md)
 - [RegisterUserInputBody](docs/RegisterUserInputBody.md)
 - [RegistrationProfile](docs/RegistrationProfile.md)
 - [RegistryOperation](docs/RegistryOperation.md)
 - [RelatedBinary](docs/RelatedBinary.md)
 - [RelativeBinaryResponse](docs/RelativeBinaryResponse.md)
 - [RemediationAgentResponse](docs/RemediationAgentResponse.md)
 - [RemediationResult](docs/RemediationResult.md)
 - [RemoveCollectionBinariesInputBody](docs/RemoveCollectionBinariesInputBody.md)
 - [RenameAppliedEvent](docs/RenameAppliedEvent.md)
 - [RenameInputBody](docs/RenameInputBody.md)
 - [RenameOutputBody](docs/RenameOutputBody.md)
 - [RenameUnnamedFunctionsMetadata](docs/RenameUnnamedFunctionsMetadata.md)
 - [RenameUnnamedFunctionsResult](docs/RenameUnnamedFunctionsResult.md)
 - [RenderedToken](docs/RenderedToken.md)
 - [ReportAPICombinationEvidence](docs/ReportAPICombinationEvidence.md)
 - [ReportAnalysisBody](docs/ReportAnalysisBody.md)
 - [ReportAnalysisResponse](docs/ReportAnalysisResponse.md)
 - [ReportBytesConstant](docs/ReportBytesConstant.md)
 - [ReportCallChain](docs/ReportCallChain.md)
 - [ReportCodeSummary](docs/ReportCodeSummary.md)
 - [ReportEvent](docs/ReportEvent.md)
 - [ReportFinding](docs/ReportFinding.md)
 - [ReportFindingEvidenceInner](docs/ReportFindingEvidenceInner.md)
 - [ReportFunctionSimilarity](docs/ReportFunctionSimilarity.md)
 - [ReportImportedAPI](docs/ReportImportedAPI.md)
 - [ReportImportedAPICall](docs/ReportImportedAPICall.md)
 - [ReportImportedAPICallEvidence](docs/ReportImportedAPICallEvidence.md)
 - [ReportInfo](docs/ReportInfo.md)
 - [ReportMeta](docs/ReportMeta.md)
 - [ReportModelInterpretation](docs/ReportModelInterpretation.md)
 - [ReportOptions](docs/ReportOptions.md)
 - [ReportReachabilityStatus](docs/ReportReachabilityStatus.md)
 - [ReportReferencedConstant](docs/ReportReferencedConstant.md)
 - [ReportResult](docs/ReportResult.md)
 - [ReportStringMatch](docs/ReportStringMatch.md)
 - [ReportSubject](docs/ReportSubject.md)
 - [RequestedConfigBody](docs/RequestedConfigBody.md)
 - [RequestedOperation](docs/RequestedOperation.md)
 - [RequeueAnalysisRequest](docs/RequeueAnalysisRequest.md)
 - [ResendVerificationEmailInputBody](docs/ResendVerificationEmailInputBody.md)
 - [ResolvedEntity](docs/ResolvedEntity.md)
 - [ResultBody](docs/ResultBody.md)
 - [RevokeBody](docs/RevokeBody.md)
 - [RollupBody](docs/RollupBody.md)
 - [RuleKind](docs/RuleKind.md)
 - [RunCancelledData](docs/RunCancelledData.md)
 - [RunDynamicExecutionInputBody](docs/RunDynamicExecutionInputBody.md)
 - [RunErrorData](docs/RunErrorData.md)
 - [RunFinishedData](docs/RunFinishedData.md)
 - [RunStartedData](docs/RunStartedData.md)
 - [SSOProvider](docs/SSOProvider.md)
 - [SSOProvidersOutputBody](docs/SSOProvidersOutputBody.md)
 - [SandboxConfig](docs/SandboxConfig.md)
 - [SandboxOptions](docs/SandboxOptions.md)
 - [SandboxRunUpdatedData](docs/SandboxRunUpdatedData.md)
 - [SandboxRunUpdatedEvent](docs/SandboxRunUpdatedEvent.md)
 - [SandboxStartMethod](docs/SandboxStartMethod.md)
 - [SandboxTimeout](docs/SandboxTimeout.md)
 - [ScheduledTaskEntry](docs/ScheduledTaskEntry.md)
 - [ScrapeThirdPartyConfig](docs/ScrapeThirdPartyConfig.md)
 - [ScreenshotEntry](docs/ScreenshotEntry.md)
 - [ScreenshotsIndex](docs/ScreenshotsIndex.md)
 - [SearchBinariesOutputBody](docs/SearchBinariesOutputBody.md)
 - [SearchFunctionsOutputBody](docs/SearchFunctionsOutputBody.md)
 - [SearchTagsOutputBody](docs/SearchTagsOutputBody.md)
 - [SecretBody](docs/SecretBody.md)
 - [SecretsAgentResponse](docs/SecretsAgentResponse.md)
 - [SectionModel](docs/SectionModel.md)
 - [SecurityFinding](docs/SecurityFinding.md)
 - [SecurityModel](docs/SecurityModel.md)
 - [SecurityScanMetadata](docs/SecurityScanMetadata.md)
 - [SecurityScanResult](docs/SecurityScanResult.md)
 - [SegmentInfo](docs/SegmentInfo.md)
 - [SendMessageRequest](docs/SendMessageRequest.md)
 - [ServiceEntry](docs/ServiceEntry.md)
 - [SessionOutputBody](docs/SessionOutputBody.md)
 - [SetBudgetInputBody](docs/SetBudgetInputBody.md)
 - [SignatureParameterEntry](docs/SignatureParameterEntry.md)
 - [SignatureParameterInput](docs/SignatureParameterInput.md)
 - [SignatureStorageEntry](docs/SignatureStorageEntry.md)
 - [SignatureStorageInput](docs/SignatureStorageInput.md)
 - [SingleCodeCertificateModel](docs/SingleCodeCertificateModel.md)
 - [SingleCodeSignatureModel](docs/SingleCodeSignatureModel.md)
 - [SinglePDBEntryModel](docs/SinglePDBEntryModel.md)
 - [SingleSectionModel](docs/SingleSectionModel.md)
 - [SizeBucketBody](docs/SizeBucketBody.md)
 - [SoftwareTypeCountsBody](docs/SoftwareTypeCountsBody.md)
 - [SourceDeltaEvent](docs/SourceDeltaEvent.md)
 - [SourceResetEvent](docs/SourceResetEvent.md)
 - [SpendBody](docs/SpendBody.md)
 - [SseEventAgentRunUpdateData](docs/SseEventAgentRunUpdateData.md)
 - [SseEventContextCompactedData](docs/SseEventContextCompactedData.md)
 - [SseEventRunCancelledData](docs/SseEventRunCancelledData.md)
 - [SseEventRunErrorData](docs/SseEventRunErrorData.md)
 - [SseEventRunFinishedData](docs/SseEventRunFinishedData.md)
 - [SseEventRunStartedData](docs/SseEventRunStartedData.md)
 - [SseEventStepFinishedData](docs/SseEventStepFinishedData.md)
 - [SseEventStepStartedData](docs/SseEventStepStartedData.md)
 - [SseEventTextMessageContentData](docs/SseEventTextMessageContentData.md)
 - [SseEventTextMessageEndData](docs/SseEventTextMessageEndData.md)
 - [SseEventTextMessageStartData](docs/SseEventTextMessageStartData.md)
 - [SseEventTitleUpdatedData](docs/SseEventTitleUpdatedData.md)
 - [SseEventToolCallArgsDeltaData](docs/SseEventToolCallArgsDeltaData.md)
 - [SseEventToolCallEndData](docs/SseEventToolCallEndData.md)
 - [SseEventToolCallProgressData](docs/SseEventToolCallProgressData.md)
 - [SseEventToolCallResultData](docs/SseEventToolCallResultData.md)
 - [SseEventToolCallStartData](docs/SseEventToolCallStartData.md)
 - [SseEventToolConfirmationAnsweredData](docs/SseEventToolConfirmationAnsweredData.md)
 - [SseEventToolConfirmationRequiredData](docs/SseEventToolConfirmationRequiredData.md)
 - [StartBatchMatchingInputBody](docs/StartBatchMatchingInputBody.md)
 - [StartMatchingForAnalysisInputBody](docs/StartMatchingForAnalysisInputBody.md)
 - [StartMatchingForFunctionsInputBody](docs/StartMatchingForFunctionsInputBody.md)
 - [StartMatchingOutputBody](docs/StartMatchingOutputBody.md)
 - [StartTrialInputBody](docs/StartTrialInputBody.md)
 - [StartupInfo](docs/StartupInfo.md)
 - [Status](docs/Status.md)
 - [StatusBody](docs/StatusBody.md)
 - [StatusInput](docs/StatusInput.md)
 - [StatusOutput](docs/StatusOutput.md)
 - [StatusResponse](docs/StatusResponse.md)
 - [StepFinishedData](docs/StepFinishedData.md)
 - [StepStartedData](docs/StepStartedData.md)
 - [StreamAiDecompilation200ResponseInner](docs/StreamAiDecompilation200ResponseInner.md)
 - [StreamEvents200ResponseInner](docs/StreamEvents200ResponseInner.md)
 - [StringMatch](docs/StringMatch.md)
 - [StringMatchEvidence](docs/StringMatchEvidence.md)
 - [StructDataType](docs/StructDataType.md)
 - [StructDefinition](docs/StructDefinition.md)
 - [Subject](docs/Subject.md)
 - [SubjectAnyOf](docs/SubjectAnyOf.md)
 - [SubjectAnyOf1](docs/SubjectAnyOf1.md)
 - [SubjectAnyOf2](docs/SubjectAnyOf2.md)
 - [SubjectAnyOf3](docs/SubjectAnyOf3.md)
 - [SubmitFeedbackBody](docs/SubmitFeedbackBody.md)
 - [SubmitFeedbackInputBody](docs/SubmitFeedbackInputBody.md)
 - [SubmitFeedbackOutputBody](docs/SubmitFeedbackOutputBody.md)
 - [SubmitUserFeedbackRequest](docs/SubmitUserFeedbackRequest.md)
 - [SubscribeMessage](docs/SubscribeMessage.md)
 - [SubscribedMessage](docs/SubscribedMessage.md)
 - [SuggestedHole](docs/SuggestedHole.md)
 - [SuggestedMemberView](docs/SuggestedMemberView.md)
 - [SuggestedTypeView](docs/SuggestedTypeView.md)
 - [SummaryData](docs/SummaryData.md)
 - [Symbols](docs/Symbols.md)
 - [Tag](docs/Tag.md)
 - [TagItem](docs/TagItem.md)
 - [TagResponse](docs/TagResponse.md)
 - [TagSearchResponse](docs/TagSearchResponse.md)
 - [TagSearchResult](docs/TagSearchResult.md)
 - [TagSearchResultBody](docs/TagSearchResultBody.md)
 - [TaskStatusResponse](docs/TaskStatusResponse.md)
 - [TcpCarvedFile](docs/TcpCarvedFile.md)
 - [Team](docs/Team.md)
 - [TeamMember](docs/TeamMember.md)
 - [Technique](docs/Technique.md)
 - [TextMessageContentData](docs/TextMessageContentData.md)
 - [TextMessageEndData](docs/TextMessageEndData.md)
 - [TextMessageStartData](docs/TextMessageStartData.md)
 - [ThreatReportResult](docs/ThreatReportResult.md)
 - [TimestampModel](docs/TimestampModel.md)
 - [TitleUpdatedData](docs/TitleUpdatedData.md)
 - [Token](docs/Token.md)
 - [TokenInputBody](docs/TokenInputBody.md)
 - [TokenResponse](docs/TokenResponse.md)
 - [TokenisedData](docs/TokenisedData.md)
 - [ToolCallArgsDeltaData](docs/ToolCallArgsDeltaData.md)
 - [ToolCallEndData](docs/ToolCallEndData.md)
 - [ToolCallProgressData](docs/ToolCallProgressData.md)
 - [ToolCallResultData](docs/ToolCallResultData.md)
 - [ToolCallStartData](docs/ToolCallStartData.md)
 - [ToolConfirmationAnsweredData](docs/ToolConfirmationAnsweredData.md)
 - [ToolConfirmationRequiredData](docs/ToolConfirmationRequiredData.md)
 - [TopFamily](docs/TopFamily.md)
 - [TraceTruncationResult](docs/TraceTruncationResult.md)
 - [TriageFunction](docs/TriageFunction.md)
 - [TriageFunctionResponse](docs/TriageFunctionResponse.md)
 - [TriageReportResponse](docs/TriageReportResponse.md)
 - [TriageResult](docs/TriageResult.md)
 - [Trial](docs/Trial.md)
 - [TrialMember](docs/TrialMember.md)
 - [TrialSummary](docs/TrialSummary.md)
 - [TrialWithMembers](docs/TrialWithMembers.md)
 - [TriggerCryptoScanInputBody](docs/TriggerCryptoScanInputBody.md)
 - [TriggerExecutionExplainInputBody](docs/TriggerExecutionExplainInputBody.md)
 - [TriggerExecutionScanInputBody](docs/TriggerExecutionScanInputBody.md)
 - [TriggerFilesystemAnalyseInputBody](docs/TriggerFilesystemAnalyseInputBody.md)
 - [TriggerFilesystemScanInputBody](docs/TriggerFilesystemScanInputBody.md)
 - [TriggerNetworkingExplainInputBody](docs/TriggerNetworkingExplainInputBody.md)
 - [TriggerNetworkingScanInputBody](docs/TriggerNetworkingScanInputBody.md)
 - [TriggerRenameUnnamedFunctionsInputBody](docs/TriggerRenameUnnamedFunctionsInputBody.md)
 - [TriggerSecurityScanInputBody](docs/TriggerSecurityScanInputBody.md)
 - [Ttp](docs/Ttp.md)
 - [TypeSuggestionsData](docs/TypeSuggestionsData.md)
 - [TypedefDataType](docs/TypedefDataType.md)
 - [TypedefDefinition](docs/TypedefDefinition.md)
 - [TypesAppliedEvent](docs/TypesAppliedEvent.md)
 - [TypesSuggestedEvent](docs/TypesSuggestedEvent.md)
 - [UnionDataType](docs/UnionDataType.md)
 - [UnionDefinition](docs/UnionDefinition.md)
 - [UnknownDataType](docs/UnknownDataType.md)
 - [UnsubscribeMessage](docs/UnsubscribeMessage.md)
 - [UnsubscribedMessage](docs/UnsubscribedMessage.md)
 - [UpdateAnalysisDataTypesInputBody](docs/UpdateAnalysisDataTypesInputBody.md)
 - [UpdateAnalysisGlobalInputBody](docs/UpdateAnalysisGlobalInputBody.md)
 - [UpdateAnalysisInputBody](docs/UpdateAnalysisInputBody.md)
 - [UpdateArrayDataType](docs/UpdateArrayDataType.md)
 - [UpdateBaseDataType](docs/UpdateBaseDataType.md)
 - [UpdateBitfieldDataType](docs/UpdateBitfieldDataType.md)
 - [UpdateDataTypeEntry](docs/UpdateDataTypeEntry.md)
 - [UpdateEnumDataType](docs/UpdateEnumDataType.md)
 - [UpdateFunctionDataType](docs/UpdateFunctionDataType.md)
 - [UpdateFunctionSignatureInputBody](docs/UpdateFunctionSignatureInputBody.md)
 - [UpdateIOCInputBody](docs/UpdateIOCInputBody.md)
 - [UpdateIssuerInputBody](docs/UpdateIssuerInputBody.md)
 - [UpdateOrganisationInputBody](docs/UpdateOrganisationInputBody.md)
 - [UpdatePasswordInputBody](docs/UpdatePasswordInputBody.md)
 - [UpdatePointerDataType](docs/UpdatePointerDataType.md)
 - [UpdateProfileInputBody](docs/UpdateProfileInputBody.md)
 - [UpdateSecretStoreInputBody](docs/UpdateSecretStoreInputBody.md)
 - [UpdateStructDataType](docs/UpdateStructDataType.md)
 - [UpdateTagsInputBody](docs/UpdateTagsInputBody.md)
 - [UpdateTeamInputBody](docs/UpdateTeamInputBody.md)
 - [UpdateTypedefDataType](docs/UpdateTypedefDataType.md)
 - [UpdateUnionDataType](docs/UpdateUnionDataType.md)
 - [UpdateUnknownDataType](docs/UpdateUnknownDataType.md)
 - [UpdateUserCreditsInputBody](docs/UpdateUserCreditsInputBody.md)
 - [UpdateUserInputBody](docs/UpdateUserInputBody.md)
 - [UpdateUserPasswordInputBody](docs/UpdateUserPasswordInputBody.md)
 - [UpgradeAnalysisModelOutputBody](docs/UpgradeAnalysisModelOutputBody.md)
 - [UploadFileType](docs/UploadFileType.md)
 - [UploadOutputBody](docs/UploadOutputBody.md)
 - [UploadResponse](docs/UploadResponse.md)
 - [UpsertAiDecomplationRatingRequest](docs/UpsertAiDecomplationRatingRequest.md)
 - [UpsertOverridesData](docs/UpsertOverridesData.md)
 - [UpsertOverridesInputBody](docs/UpsertOverridesInputBody.md)
 - [UpsertRatingInputBody](docs/UpsertRatingInputBody.md)
 - [User](docs/User.md)
 - [UserActivityResponse](docs/UserActivityResponse.md)
 - [UserCredits](docs/UserCredits.md)
 - [UserIdentity](docs/UserIdentity.md)
 - [UserProfile](docs/UserProfile.md)
 - [VaddrRange](docs/VaddrRange.md)
 - [VirusTotalScanMetadata](docs/VirusTotalScanMetadata.md)
 - [VirusTotalScanResult](docs/VirusTotalScanResult.md)
 - [WSClientMessage](docs/WSClientMessage.md)
 - [WSServerMessage](docs/WSServerMessage.md)
 - [WarningEvent](docs/WarningEvent.md)
 - [WorkflowDayBody](docs/WorkflowDayBody.md)
 - [WorkflowProgress](docs/WorkflowProgress.md)
 - [Workspace](docs/Workspace.md)
 - [XrefFromBody](docs/XrefFromBody.md)
 - [XrefFromResponse](docs/XrefFromResponse.md)
 - [XrefIntoBody](docs/XrefIntoBody.md)
 - [XrefResponse](docs/XrefResponse.md)
 - [XrefSegmentBody](docs/XrefSegmentBody.md)
 - [XrefToResponse](docs/XrefToResponse.md)
