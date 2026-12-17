# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.12.2, 2026-12-17

- Regenerated the generated code (1 file changed, 55 insertions(+), 842 deletions(-)).
- `(*Client).CreateScriptV1ScriptsPost`: removed.
- `(*Client).CreateScriptV1ScriptsPostWithBody`: removed.
- `(*Client).DeployScriptV1ScriptsScriptIdDeployPost`: removed.
- `(*Client).DeployScriptV1ScriptsScriptIdDeployPostWithBody`: removed.
- `(*Client).RunScriptV1ScriptsScriptIdRunPost`: removed.
- `(*ClientWithResponses).CreateScriptV1ScriptsPostWithBodyWithResponse`: removed.
- `(*ClientWithResponses).CreateScriptV1ScriptsPostWithResponse`: removed.
- `(*ClientWithResponses).DeployScriptV1ScriptsScriptIdDeployPostWithBodyWithResponse`: removed.
- `(*ClientWithResponses).DeployScriptV1ScriptsScriptIdDeployPostWithResponse`: removed.
- `(*ClientWithResponses).RunScriptV1ScriptsScriptIdRunPostWithResponse`: removed.
- `ClientInterface.CreateScriptV1ScriptsPost, method set of *ClientWithResponses`: removed.
- `ClientInterface.CreateScriptV1ScriptsPost`: removed.
- `ClientInterface.CreateScriptV1ScriptsPostWithBody, method set of *ClientWithResponses`: removed.
- `ClientInterface.CreateScriptV1ScriptsPostWithBody`: removed.
- `ClientInterface.DeployScriptV1ScriptsScriptIdDeployPost, method set of *ClientWithResponses`: removed.
- `ClientInterface.DeployScriptV1ScriptsScriptIdDeployPost`: removed.
- `ClientInterface.DeployScriptV1ScriptsScriptIdDeployPostWithBody, method set of *ClientWithResponses`: removed.
- `ClientInterface.DeployScriptV1ScriptsScriptIdDeployPostWithBody`: removed.
- `ClientInterface.RunScriptV1ScriptsScriptIdRunPost, method set of *ClientWithResponses`: removed.
- `ClientInterface.RunScriptV1ScriptsScriptIdRunPost`: removed.
- `ClientWithResponsesInterface.CreateScriptV1ScriptsPostWithBodyWithResponse`: removed.
- `ClientWithResponsesInterface.CreateScriptV1ScriptsPostWithResponse`: removed.
- `ClientWithResponsesInterface.DeployScriptV1ScriptsScriptIdDeployPostWithBodyWithResponse`: removed.
- `ClientWithResponsesInterface.DeployScriptV1ScriptsScriptIdDeployPostWithResponse`: removed.
- `ClientWithResponsesInterface.RunScriptV1ScriptsScriptIdRunPostWithResponse`: removed.
- `CreateScriptRequest`: removed.
- `CreateScriptResponse`: removed.
- `CreateScriptV1ScriptsPostJSONRequestBody`: removed.
- `CreateScriptV1ScriptsPostParams`: removed.
- `CreateScriptV1ScriptsPostResponse`: removed.

## v0.12.1, 2026-12-17

- Regenerated the generated code (1 file changed, 8 insertions(+), 3 deletions(-)).
- `WorkflowRunResponse.QueuedReason`: added.

## v0.12.0, 2026-12-16

- Removed the `StreamTransport` field (`stream_transport`) from `BrowserSessionResponse`. Code that reads it must change.
- Updated the doc comment on `BrowserSessionResponse.VncStreamingSupported`. It now says the flag shows whether the session can serve a live view, and that the name is kept for compatibility.
- `ParseDeleteWorkflowV1AgentsWorkflowIdDeletePostResponse` now accepts a 404 response without a content type and returns it without a parsed body.

## v0.11.3, 2026-12-15

- Added optional `MaxWaitSeconds`, `ReceivedAfter`, `ReceivedSinceRunStart`, `SkipLabel` and `UnreadOnly` fields (`max_wait_seconds`, `received_after`, `received_since_run_start`, `skip_label`, `unread_only`) to `EmailInboxBlock` and `EmailInboxBlockYAML`. They make the block wait for a matching email and filter by time, label and read state.
- Added optional `AzureClientId`, `AzureClientSecret` and `AzureTenantId` fields (`azure_client_id`, `azure_client_secret`, `azure_tenant_id`) to `FileDownloadBlock`, `FileDownloadBlockYAML`, `FileUploadBlock` and `FileUploadBlockYAML`.
- Added the `PrintPageCaptureFormat` type with constants `PrintPageCaptureFormatPdf` and `PrintPageCaptureFormatPng`, and an optional `CaptureFormat` field (`capture_format`) on `PrintPageBlock` and `PrintPageBlockYAML`.
- Added a doc comment to `SendEmailBlockYAML.FileAttachments`.

## v0.11.2, 2026-12-12

- Updated the doc comment on `SendEmailBlockYAML.Sender`. `Sender` is required with `custom_smtp_host`. Skyvern Cloud ignores it when `custom_smtp_host` is not set, and connected email transports do not use it.

## v0.11.1, 2026-12-11

- Added optional `ActionId` (`action_id`), `ActionOrder` (`action_order`) and `ActionType` (`action_type`) fields to `Artifact`. They are set on screenshot artifacts that belong to an action, in the response of the run artifacts endpoint.
- Added an optional `TotpVerificationUrl` field, sent as `totp_verification_url`, to `CodeBlock` and `CodeBlockYAML`. It is a webhook the worker asks for one-time codes and magic links.
- Added optional `MaxRetries`, `RetryDelaySeconds` and `RetryNonIdempotent` fields (`max_retries`, `retry_delay_seconds`, `retry_non_idempotent`) to `HttpRequestBlock` and `HttpRequestBlockYAML`. They control request retries, and POST and PATCH retry only when `RetryNonIdempotent` is true.
- Raised the Go version in `go.mod` and `Dockerfile.dev` to 1.26.12, which fixes three `net/http` vulnerabilities (GO-2026-7049, GO-2026-7051, GO-2026-7052) reported by `govulncheck`.

## v0.11.0, 2026-12-10

- Removed the `ComputerUseAgentLoop` type and its constants `ComputerUseAgentLoopTaskV1` and `ComputerUseAgentLoopVendorSdk`.
- Removed the `AgentLoop` field (`agent_loop`) from `ComputerUseBlock` and `ComputerUseBlockYAML`.
- Added an optional `EnableExternalDownloads` field, sent as `enable_external_downloads`, to `CreateBrowserSessionRequest`. It turns on explicit file retrieval for a standalone Anchor session, which a run cannot adopt.
- Added an optional `TriggerEmail` field, sent as `trigger_email`, to `EmailInboxBlock` and `EmailInboxBlockYAML`. When set, the block works only on the email that started the run.
- Documented `EmailInboxBlockYAML.MessageId` and `GoogleSheetsWriteBlockYAML.Values`.

## v0.10.6, 2026-12-09

- Added `WorkflowParameterSensitivitySecret` (`secret`) to `WorkflowParameterSensitivity`. Its `Valid` method accepts it.

## v0.10.5, 2026-12-08

- Added an optional `RequestedBy` field, sent as `requested_by`, to `TaskRunListItem`. It holds the ID of the user who asked Ember to start the run, when Ember started it.
- Added an optional `ExcludeEmberRuns` field, sent as the `exclude_ember_runs` query parameter, to `GetRunsV2V1RunsGetParams`. When true, the run list leaves out the test runs Ember starts while it builds an agent. They are listed by default.

## v0.10.4, 2026-12-06

- Added `WorkflowParameterSensitivity`, a string enum with `WorkflowParameterSensitivityPermissive` (`permissive`) and `WorkflowParameterSensitivityRedacted` (`redacted`). Its `Valid` method accepts both.
- Added an optional `Sensitivity` field, sent as `sensitivity`, to `WorkflowParameter` and `WorkflowParameterYAML`.

## v0.10.3, 2026-12-05

- Added `EmailTransportOutlook` (`outlook`) to `EmailTransport`. Its `Valid` method accepts it.
- Added an optional `EmberAuthored` field, sent as `ember_authored`, to `Workflow`. It is true when Ember wrote any version of the agent and is set by the detail endpoint only.
- Added an optional `EmberSessionId` field, sent as `ember_session_id`, to `WorkflowRun`. It holds the ID of the Ember chat that started the run.
- `Workflow.CopilotAuthored` and `WorkflowRun.CopilotSessionId` are now marked deprecated. They carry the same values as `EmberAuthored` and `EmberSessionId`.
- Doc comment changes: the copilot is now called Ember in `CodeBlockYAML` and the workflow `CompletionContract` fields. `CreatedBy` on `BrowserSessionResponse`, `Workflow` and `WorkflowRun` documents the `copilot` value. `RunnableType` on `BrowserSessionResponse` documents `copilot_build_test_prestart`.
- `CredentialId` and `Sender` on `SendEmailBlockYAML` no longer say they are Gmail only. `Sender` is required for SMTP.

## v0.10.2, 2026-12-03

- Added `ComputerUseAgentLoop`, a string enum with `ComputerUseAgentLoopTaskV1` (`task_v1`) and `ComputerUseAgentLoopVendorSdk` (`vendor_sdk`). Its `Valid` method accepts both.
- Added an optional `AgentLoop` field, sent as `agent_loop`, to `ComputerUseBlock` and `ComputerUseBlockYAML`. It picks the step loop or the vendor's own SDK loop.
- Doc comment changes: `JsonSchema` on `FileParserBlockYAML` now says a separate model reads the parsed content, cut at 256,000 tokens, and its answer replaces the content as the block output. A ZIP archive ignores it.
- `ResponseBody` on `RunWebhookReplayResponse` is documented as always null.
- `UpdateBrowserSessionRequest` and the `UpdateBrowserSessionV1BrowserSessionsBrowserSessionIdPatch` docs now say a session on an external browser provider fixes `generate_browser_profile` at creation and returns 409 on update.

## v0.10.1, 2026-12-01

- Added the `computer_use` block. New types are `ComputerUseBlock`, `ComputerUseBlockYAML`, `ComputerUseBlock_DataSchema`, `ComputerUseBlock_Parameters_Item`, `ComputerUseBlockBlockType`, `ComputerUseBlockYAMLBlockType` and their `ComputerUseBlockBlockTypeComputerUse` and `ComputerUseBlockYAMLBlockTypeComputerUse` constants, plus `ComputerUseBlockDataSchema0`, `ComputerUseBlockDataSchema1` and `ComputerUseBlockDataSchema2`.
- Added `BlockTypeComputerUse` to `BlockType`. Its `Valid` method accepts it.
- The block unions `WorkflowDefinition_Blocks_Item`, `WorkflowDefinitionYAML_Blocks_Item`, `ForLoopBlock_LoopBlocks_Item`, `ForLoopBlockYAML_LoopBlocks_Item`, `WhileLoopBlock_LoopBlocks_Item` and `WhileLoopBlockYAML_LoopBlocks_Item` gained `AsComputerUseBlock`, `FromComputerUseBlock` and `MergeComputerUseBlock` (the `YAML` unions use the `ComputerUseBlockYAML` names).
- Added `ArtifactTypeSearchResponse`, the `search_response` artifact type. `ArtifactType.Valid` accepts it.
- Doc comment changes: `ExtraHttpHeaders` on `WorkflowCreateYAMLRequest` now says responses show values as `***` unless a value is one bare parameter reference. A `***` value keeps the stored value on updates and runs, and is rejected with 422 when no value is stored. Creating a workflow drops `***` entries.
- The run search docs for `extra_http_headers` now say the search covers header names and bare `{{ parameter }}` values.
- The step docs for `MaxTurns` and `Tools` now say the last turn allows `finish` and `fail`, and that `fail` is always offered.

## v0.10.0, 2026-11-25

- Breaking: the apply and extract recipe methods take a new `params` argument after the context. This covers `Client.ApplyToJobV1RecipesJobsApplyPost`, `Client.ExtractJobApplicationV1RecipesJobsExtractPost`, their `WithBody` variants, the `WithResponse` and `WithBodyWithResponse` methods on `ClientWithResponses`, and `NewApplyToJobV1RecipesJobsApplyPostRequest`, `NewExtractJobApplicationV1RecipesJobsExtractPostRequest` and their `WithBody` variants. The `ClientInterface` and `ClientWithResponsesInterface` methods changed the same way. Pass nil to keep the old behavior.
- Added `ApplyToJobV1RecipesJobsApplyPostParams` and `ExtractJobApplicationV1RecipesJobsExtractPostParams`, each with an optional `XMaxStepsOverride` field sent as the `x-max-steps-override` header. It caps the steps each task in the run may take and overrides the organization limit.
- Breaking: `OtherInformation` on `ApplyToJobV1RecipesJobsApplyPostJSONBody` and `ApplyToJobV1RecipesJobsApplyPostJSONRequestBody` changed from `interface{}` to `*ApplyToJobV1RecipesJobsApplyPostJSONBody_OtherInformation`. The new union holds `ApplyToJobV1RecipesJobsApplyPostJSONBodyOtherInformation0` (an object) or `ApplyToJobV1RecipesJobsApplyPostJSONBodyOtherInformation1` (an array). The API rejects plain text.
- Added an optional `CredentialId` field, sent as `credential_id`, to `ApplyToJobV1RecipesJobsApplyPostJSONBody`, `ApplyToJobV1RecipesJobsApplyPostJSONRequestBody`, `ApplyToJobV1RecipesJobsApplyPostMultipartBody` and `ApplyToJobV1RecipesJobsApplyPostMultipartRequestBody`. It names a saved password credential to use in place of username, password and `PersistCredentials`. The `job_url` must be on a website saved on the credential.
- The doc comment for `CreateSheetIfMissing` on `GoogleSheetsWriteBlockYAML` now says it adds the tab named by `sheet_name` and that the spreadsheet must already exist. The field type is unchanged.

## v0.9.0, 2026-11-24

- Breaking: the retry run methods now take a JSON request body. `Client.RetryWorkflowRunV1WorkflowsRunsWorkflowRunIdRetryPost`, `ClientWithResponses.RetryWorkflowRunV1WorkflowsRunsWorkflowRunIdRetryPostWithResponse` and `NewRetryWorkflowRunV1WorkflowsRunsWorkflowRunIdRetryPostRequest` have a new `RetryWorkflowRunV1WorkflowsRunsWorkflowRunIdRetryPostJSONRequestBody` parameter after `params`. The matching `ClientInterface` and `ClientWithResponsesInterface` methods changed the same way.
- Added `RetryWorkflowRunV1WorkflowsRunsWorkflowRunIdRetryPostWithBody`, `RetryWorkflowRunV1WorkflowsRunsWorkflowRunIdRetryPostWithBodyWithResponse` and `NewRetryWorkflowRunV1WorkflowsRunsWorkflowRunIdRetryPostRequestWithBody` for sending a raw body with a content type.
- Added `BodyRetryWorkflowRunV1WorkflowsRunsWorkflowRunIdRetryPost`, with an optional `OtpRequestId` field sent as `otp_request_id`.
- Added an optional `OtpRequestId` field to `TOTPCodeCreate`, `TOTPCode`, `TaskRunRequestInput`, `TaskRunRequestOutput`, `WorkflowRunRequestInput` and `WorkflowRunRequestOutput`. It marks a request for strict run-bound OTP delivery. Omitting it keeps the old behavior.
- `TOTPCode` gained optional `ClaimedAt`, `ClaimedByTaskId`, `ClaimedByWorkflowRunId` and `RejectedAt` fields.
- `FileUploadBlock` and `FileUploadBlockYAML` gained an optional `GoogleDriveSaveAsSheet` field, sent as `google_drive_save_as_sheet`.
- Added `PowerBIQueryBlockCredentialSourceNative` and `PowerBIQueryBlockYAMLCredentialSourceNative`, the `native` credential source. Their `Valid` methods accept it.

## v0.8.6, 2026-11-21

- The doc comment for `OriginalCreatedBy` on `Workflow` now says the field is populated by the list and detail endpoints. It said the list endpoint only. No fields, types or signatures changed.

## v0.8.5, 2026-11-20

- The doc comment for `IdempotencyKey` on `CreateWorkflowV1AgentsPostParams` now says a repeat request with the same key returns the agent the first request created. It also says that when the header is sent, `workflow_permanent_id` is `wpid_` followed by 64 hexadecimal characters instead of digits. No fields, types or signatures changed.

## v0.8.4, 2026-11-19

- The doc comment for `BuildSource` on `Workflow` and for the `WorkflowBuildSource` type now says the `copilot` value is Ember, Skyvern's agent builder, and that the value keeps the old name. It said the workflow copilot. No fields, types or signatures changed.

## v0.8.3, 2026-11-18

- Added the `integration_action` workflow block. `IntegrationActionBlock` and `IntegrationActionBlockYAML` have `ActionId`, `IntegrationId`, `ConnectionId`, `Inputs`, `Label`, `Model` and the usual block fields such as `ContinueOnFailure`, `NextBlockLabel` and `OutputParameter`. `ConnectionId` is the connected account the action runs as. `IntegrationActionBlock_Parameters_Item` holds the parameter union.
- Added `IntegrationActionBlockBlockType` and `IntegrationActionBlockYAMLBlockType`, each with a `Valid` method and the single value `IntegrationActionBlockBlockTypeIntegrationAction` or `IntegrationActionBlockYAMLBlockTypeIntegrationAction`. `BlockType` gained `BlockTypeIntegrationAction`.
- The block unions `WorkflowDefinition_Blocks_Item`, `WorkflowDefinitionYAML_Blocks_Item`, `ForLoopBlock_LoopBlocks_Item`, `ForLoopBlockYAML_LoopBlocks_Item`, `WhileLoopBlock_LoopBlocks_Item` and `WhileLoopBlockYAML_LoopBlocks_Item` gained `AsIntegrationActionBlock`, `FromIntegrationActionBlock` and `MergeIntegrationActionBlock` methods, with `YAML` suffixed variants on the YAML unions.
- Added the `EmailOrganizeAction` type with the values `EmailOrganizeActionArchive`, `EmailOrganizeActionLabel`, `EmailOrganizeActionMarkRead` and `EmailOrganizeActionMove`. It has a `Valid` method.
- `EmailInboxBlock` and `EmailInboxBlockYAML` gained optional `OrganizeAction` and `OrganizeLabel` fields, sent as `organize_action` and `organize_label`. `OrganizeAction` is a `*EmailOrganizeAction`, the change applied to every matched email. `OrganizeLabel` is a `*string` naming an existing Gmail label for the `label` and `move` actions, and must be literal text.
- The doc comment for `Tools` on `AgentStepBlockYAML` now says an integration action is named `<integration id>__<action id>`, such as `gmail__read_inbox`, and that `load_skill` and `read_skill_resource` are offered only when the run has skills.

## v0.8.2, 2026-11-12

- Added the `BotProtection` type, a string with the values `BotProtectionAkamai`, `BotProtectionCloudflare`, `BotProtectionHcaptcha` and `BotProtectionRecaptcha`. It has a `Valid` method.
- `CreateBrowserSessionRequest` gained an optional `BotProtection` field, a `*BotProtection` sent as `bot_protection`. It names the service a site uses to tell people from automated browsers, such as a captcha.
- The doc comment for `MaxSteps` on `TaskRunRequestInput` and `TaskRunRequestOutput` now says a run with more steps can cost more, where it said you are charged per step. The field type is unchanged.
- The Go version in `go.mod` moved from 1.26.10 to 1.26.11, which fixes the `net/http` crash GO-2026-6859 flagged by govulncheck. The development image `Dockerfile.dev` uses `golang:1.26.11-trixie`.

## v0.8.1, 2026-11-11

- `SendEmailBlock` and `SendEmailBlockYAML` gained optional `ConnectionId` and `CredentialSource` fields, both sent as `connection_id` and `credential_source`. `ConnectionId` is a `*string`. When `CredentialSource` is `nango`, the block sends from the connected account named by `ConnectionId` instead of `CredentialId`.
- Added the types `SendEmailBlockCredentialSource` and `SendEmailBlockYAMLCredentialSource`, with the values `SendEmailBlockCredentialSourceNango`, `SendEmailBlockCredentialSourceNative`, `SendEmailBlockYAMLCredentialSourceNango` and `SendEmailBlockYAMLCredentialSourceNative`. Each type has a `Valid` method.

## v0.8.0, 2026-11-10

- Breaking: the `BitwardenClientIdAwsSecretKey`, `BitwardenClientSecretAwsSecretKey` and `BitwardenMasterPasswordAwsSecretKey` fields changed from `string` to `*string` on `BitwardenCreditCardDataParameterYAML`, `BitwardenLoginCredentialParameterYAML` and `BitwardenSensitiveInformationParameterYAML`. Code that sets or reads them must use a pointer.
- `EmailInboxBlock` and `EmailInboxBlockYAML` gained an optional `MessageId` field, a `*string` sent as `message_id`.
- `SendEmailBlock` and `SendEmailBlockYAML` gained an optional `ReplyToMessageId` field, a `*string` sent as `reply_to_message_id`. It is the Gmail message ID to reply to in its original thread and needs send and read permissions.
- Added a doc comment to `MaxStepsPerRun` on `ActionBlockYAML`, `ExtractionBlockYAML`, `FileDownloadBlockYAML`, `LoginBlockYAML`, `NavigationBlockYAML`, `TaskBlockYAML` and `ValidationBlockYAML`. It says the value is a budget, not an exact stop, and that the skyvern-3.0 engine runs at least 24 steps except on action and validation blocks. The field type is unchanged.

## v0.7.1, 2026-11-07

- `CredentialVaultType` gained the value `CredentialVaultTypeAwsSecretsManager` (`aws_secrets_manager`). `CredentialVaultType.Valid` accepts it.
- `CredentialResponse` gained an optional `ExtraSiteUrls` field, a `*[]string` sent as `extra_site_urls`. It lists more sites the login may sign in on.

## v0.7.0, 2026-11-05

- Removed `RunEngineYutoriNavigator`, `RunTypeYutoriNavigator` and `TaskRunResponseRunTypeYutoriNavigator`, because the Skyvern API no longer lists `yutori-navigator` and `yutori_navigator`. Code that uses these constants must drop them. `Valid` on `RunEngine`, `RunType` and `TaskRunResponseRunType` no longer accepts those values.
- `EmailInboxBlock` and `EmailInboxBlockYAML` gained optional `ConnectionId` and `CredentialSource` fields. The new types are `EmailInboxBlockCredentialSource` and `EmailInboxBlockYAMLCredentialSource`, with the values `EmailInboxBlockCredentialSourceNango`, `EmailInboxBlockCredentialSourceNative`, `EmailInboxBlockYAMLCredentialSourceNango` and `EmailInboxBlockYAMLCredentialSourceNative`.
- The `JSON200` field and `GetJSON200` method changed from `*interface{}` to `*json.RawMessage` on the response types of `DeleteWorkflowV1AgentsWorkflowIdDeletePost`, `GetArtifactContentV1ArtifactsArtifactIdContentGet`, `CloseBrowserSessionV1BrowserSessionsBrowserSessionIdClosePost`, `CancelRunV1RunsRunIdCancelPost` and `RunScriptV1ScriptsScriptIdRunPost`. The matching `Parse...Response` functions decode into `json.RawMessage`. Code that reads `JSON200` as an `interface{}` must unmarshal the raw bytes instead.
- `scripts/patch-spec.sh` now gives empty JSON response schemas the Go type `json.RawMessage`, which causes the `JSON200` change above.

## v0.6.6, 2026-11-04

- `PowerBIQueryBlock` and `PowerBIQueryBlockYAML` gained an optional `CredentialSource` field, sent as `credential_source`. Its types are the new `PowerBIQueryBlockCredentialSource` and `PowerBIQueryBlockYAMLCredentialSource`, each with the single value `PowerBIQueryBlockCredentialSourceNango` or `PowerBIQueryBlockYAMLCredentialSourceNango` (`nango`) and a `Valid` method.
- `BrowserSessionResponse` gained a `BrowserAddressRedacted` field, a `*bool` that is true when the browser address was withheld because the caller cannot connect.
- The doc comment for `PowerBIQueryBlockYAML.ConnectionId` now says "Power BI connection ID" where it said "Microsoft OAuth credential ID".
- The doc comment for `AgentStepBlockYAML.Tools` now says `login` is offered only when `parameter_keys` lists a credential parameter. The field type is unchanged.

## v0.6.5, 2026-10-31

- `CredentialVaultType` gained the value `CredentialVaultTypeBitwardenConnected` (`bitwarden_connected`). `CredentialVaultType.Valid` accepts it.
- The doc comment for `AgentStepBlockYAML.Tools` changed. It now says `finish` and `read_run_data` are always offered, and that without a list the step has no other tools, where it said the step is offered every tool. The field type is unchanged.

## v0.6.4, 2026-10-30

- Added the `powerbi_query` workflow block. `PowerBIQueryBlock` and `PowerBIQueryBlockYAML` have `ConnectionId`, `DatasetId`, `Query`, `MaxRows`, `Label`, `OutputParameter`, `Model`, `Parameters` and the usual block fields such as `ContinueOnFailure`, `DisableCache` and `NextBlockLabel`. Their `BlockType` has the single value `PowerBIQueryBlockBlockTypePowerbiQuery` or `PowerBIQueryBlockYAMLBlockTypePowerbiQuery`. `PowerBIQueryBlock_Parameters_Item` holds the parameter union. The upstream spec says saves are unavailable until the Power BI catalog status is live.
- `BlockType` gained `BlockTypePowerbiQuery`.
- The block unions `WorkflowDefinition_Blocks_Item`, `WorkflowDefinitionYAML_Blocks_Item`, `ForLoopBlock_LoopBlocks_Item`, `ForLoopBlockYAML_LoopBlocks_Item`, `WhileLoopBlock_LoopBlocks_Item` and `WhileLoopBlockYAML_LoopBlocks_Item` gained `AsPowerBIQueryBlock`, `FromPowerBIQueryBlock` and `MergePowerBIQueryBlock` methods, with `YAML` suffixed variants on the YAML unions.
- The YAML loop unions `ForLoopBlockYAML_LoopBlocks_Item` and `WhileLoopBlockYAML_LoopBlocks_Item` gained `Discriminator` and `ValueByDiscriminator` methods.
- `AgentStepBlock` and `AgentStepBlockYAML` gained the optional `Tools` field, the list of tools the step may call. Without it the step is offered every tool.

## v0.6.3, 2026-10-29

- Added doc comments to `AgentStepBlockYAML` fields `DataSchema`, `MaxTurns`, `ParameterKeys` and `Prompt`. `DataSchema` is the JSON Schema of the answer the step returns, `MaxTurns` is how many model turns the step may take, `ParameterKeys` lists the parameters and earlier block outputs the step uses, and `Prompt` is rendered as a Jinja template before the step starts.
- No fields, types or signatures changed.

## v0.6.2, 2026-10-27

- Added the `agent_step` workflow block. `AgentStepBlock` and `AgentStepBlockYAML` have `Label`, `Prompt`, `OutputParameter`, `MaxTurns`, `DataSchema`, `Model`, `Parameters` and the usual block fields such as `ContinueOnFailure`, `DisableCache` and `NextBlockLabel`. Their `BlockType` has the single value `AgentStepBlockBlockTypeAgentStep` or `AgentStepBlockYAMLBlockTypeAgentStep`. `AgentStepBlock_Parameters_Item` holds the parameter union.
- `BlockType` gained `BlockTypeAgentStep`.
- The block unions `WorkflowDefinition_Blocks_Item`, `WorkflowDefinitionYAML_Blocks_Item`, `ForLoopBlock_LoopBlocks_Item`, `ForLoopBlockYAML_LoopBlocks_Item`, `WhileLoopBlock_LoopBlocks_Item` and `WhileLoopBlockYAML_LoopBlocks_Item` gained `AsAgentStepBlock`, `FromAgentStepBlock` and `MergeAgentStepBlock` methods, with `YAML` suffixed variants on the YAML unions.
- `WorkflowRunTriggerType` gained the value `WorkflowRunTriggerTypeSeoRecipeSubmit`.

## v0.6.1, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.6.0, 2026-10-26

- Added Twilio credential endpoints. `(*Client).CreateTwilioCredentialV1IntegrationsTwilioCredentialsPost`, `GetTwilioCredentialV1IntegrationsTwilioCredentialsGet` and `DeleteTwilioCredentialV1IntegrationsTwilioCredentialsDelete` send the requests. Each has a `WithResponse` variant on `ClientWithResponses`, a `New...Request` builder and a `Parse...Response` function. The body type is `CreateTwilioCredentialRequest`, and the stored credential is returned as `TwilioCredentialResponse`, `TwilioCredential` or `TwilioCredentialSafe`.
- Added Twilio phone number endpoints: `ListTwilioPhoneNumbersV1IntegrationsTwilioPhoneNumbersGet`, `ListRegisteredPhoneNumbersV1IntegrationsTwilioPhoneNumberRegistryGet`, `EnableTwilioPhoneNumberV1IntegrationsTwilioPhoneNumbersEnablePost` and `DisableTwilioPhoneNumberV1IntegrationsTwilioPhoneNumbersDisablePost`. The new types are `TwilioPhoneNumberInfo`, `EnablePhoneNumberRequest` and `DisablePhoneNumberRequest`.
- Added managed SMS number endpoints: `SearchAvailableNumbersV1SmsNumbersAvailableGet`, `ListManagedNumbersV1SmsNumbersGet`, `ProvisionManagedNumberV1SmsNumbersPost` and `ReleaseManagedNumberV1SmsNumbersPhoneNumberIdReleasePost`. The new types are `AvailableManagedPhoneNumber`, `ProvisionManagedNumberRequest` and `OrganizationPhoneNumberResponse`, whose `Status` is `OrganizationPhoneNumberResponseStatus` with values such as `OrganizationPhoneNumberResponseStatusActive` and `OrganizationPhoneNumberResponseStatusDisabled`.
- `ClientInterface` gained the 15 new client methods and `ClientWithResponsesInterface` gained the 15 new `WithResponse` methods. Custom types that implement either interface, such as test mocks, must add them.
- The `ApplyToJobV1RecipesJobsApplyPost`, `ExtractJobApplicationV1RecipesJobsExtractPost` and `ListJobRecipeRunsV1RecipesJobsRunsGet` request builders moved within `client.gen.go`. Their signatures are unchanged.
- The doc comments for `SearchKey` and the 30 day search window on the run listing parameters were reworded.

## v0.5.1, 2026-10-25

- `AuditEventExportRow` gained an `ImpersonatedBy` field, a `*string`.
- `FileDownloadBlock` and `FileDownloadBlockYAML` gained a `SftpSourcePath` field, a `*string` sent as `sftp_source_path`.

## v0.5.0, 2026-10-24

- Added the run activity export endpoint. `(*Client).ExportRunActivityV1AuditEventsRunsExportGet` and `(*ClientWithResponses).ExportRunActivityV1AuditEventsRunsExportGetWithResponse` send the request, built by `NewExportRunActivityV1AuditEventsRunsExportGetRequest` and parsed by `ParseExportRunActivityV1AuditEventsRunsExportGetResponse`. The result type is `ExportRunActivityV1AuditEventsRunsExportGetResponse`.
- Added `ExportRunActivityV1AuditEventsRunsExportGetParams` with a `Format` of type `ExportRunActivityV1AuditEventsRunsExportGetParamsFormat`, which has the values `ExportRunActivityV1AuditEventsRunsExportGetParamsFormatCsv` and `ExportRunActivityV1AuditEventsRunsExportGetParamsFormatJson`.
- Added `RunActivityExportResponse`, with `Rows` and `Next`, and `RunActivityExportRow`, one row per workflow run.
- `ClientInterface` gained `ExportRunActivityV1AuditEventsRunsExportGet` and `ClientWithResponsesInterface` gained `ExportRunActivityV1AuditEventsRunsExportGetWithResponse`. Custom types that implement either interface, such as test mocks, must add the new method.
- `ExportAuditEventsV1AuditEventsExportGetParams` gained `Action`, `ActorUserId` and `ResourceType` filter fields, all `*string`.
- `Action` gained a `DownloadUrl` field, a `*string` with the origin URL recorded by a download action.

## v0.4.0, 2026-10-23

- `WorkflowCreateYAMLRequest` lost its `RecordingId` field, which the Skyvern API no longer has. Code that sets `RecordingId` must drop it.
- `AuditExportDenialDetail` gained `Action` and `Role` fields, both `*string`.
- The Go pin moves from 1.26.9 to 1.26.10 in `go.mod`, `Dockerfile.dev` and the agent skill setup notes, because govulncheck flagged GO-2026-6809 in `crypto/x509`. The development image also moves to `ca-certificates` 20261020-r0.

## v0.3.1, 2026-10-20

- `GetWorkflowRunsV1WorkflowsRunsGetParams` gained `CreatedAtStart` and `CreatedAtEnd` fields, both `*time.Time`. `CreatedAtStart` includes runs created at or after the timestamp. `CreatedAtEnd` includes only runs created before it. `NewGetWorkflowRunsV1WorkflowsRunsGetRequest` sends them as the `created_at_start` and `created_at_end` query parameters.
- A free-text `SearchKey` on the workflow runs listing now covers only the 30 days before `CreatedAtEnd` (or before now) unless `CreatedAtStart` is set. A complete browser profile ID or browser session ID is not limited. Set `CreatedAtStart` to search older runs.
- The doc comments for `GetWorkflowRunsV1WorkflowsRunsGet` and its `WithResponse` variant describe the search window and the new fields.

## v0.3.0, 2026-10-19

- `(*Client).UpdateWorkflowV1AgentsWorkflowIdPost` and `(*ClientWithResponses).UpdateWorkflowV1AgentsWorkflowIdPostWithResponse` take a `WorkflowRequest` body again instead of `WorkflowUpdateRequest`. The alias `UpdateWorkflowV1AgentsWorkflowIdPostJSONRequestBody` points back to `WorkflowRequest`. The types `WorkflowUpdateRequest`, `WorkflowUpdateYAMLRequest`, `WorkflowUpdateYAMLRequestProxyLocation2` and `WorkflowUpdateYAMLRequest_ProxyLocation`, added in v0.2.0, are removed. Code that builds a `WorkflowUpdateRequest` for this call needs to switch back to `WorkflowRequest`.
- `BrowserProfile` gained a `LinkedCredentialId` field, the ID of the linked credential.
- `CredentialResponse` gained an `ItemId` field and a `VaultId` field, the 1Password item and vault IDs for a linked credential, and an `UpstreamMissingAt` field, the time the linked 1Password item was last found missing upstream.
- Deleting a workflow no longer parses a 404 response as no content. A 404 is unhandled again, as it was before v0.2.0.

## v0.2.0, 2026-10-17

- `(*Client).UpdateWorkflowV1AgentsWorkflowIdPost` and `(*ClientWithResponses).UpdateWorkflowV1AgentsWorkflowIdPostWithResponse` now take a `WorkflowUpdateRequest` body instead of `WorkflowRequest`. The alias `UpdateWorkflowV1AgentsWorkflowIdPostJSONRequestBody` now points to `WorkflowUpdateRequest`, which accepts a `YamlDefinition` string or a `JsonDefinition` of the new `WorkflowUpdateYAMLRequest` type. Code that builds a `WorkflowRequest` for this call needs to switch to the new type.
- `Workflow` gained a `BuildSource` field of the new type `WorkflowBuildSource`, which records whether a workflow version was written by the UI, the workflow copilot, an MCP client, the CLI, another API caller, or Skyvern itself.
- `CredentialVaultType` gained a new value, `CredentialVaultTypeOnepassword`, for credentials stored in 1Password.
- `WorkflowSchedule` gained a `CreatedBy` field, the user the schedule runs as. It is null for schedules created before owners were recorded.
- `CreateBrowserSessionV1BrowserSessionsPostResponse` gained a `JSON429` field and a `GetJSON429` method for a new rate limit response, with error code `CreateBrowserSessionV1BrowserSessionsPost429JSONResponseBodyErrorCodeTooManyStartingBrowserSessions`.
- Deleting a workflow now parses a 404 response with no body instead of leaving it unhandled.
- The doc comments for workflow run trigger type `mcp` now mention the Skyvern CLI as well as first-party MCP clients.

## v0.1.1, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.0, 2026-10-17

- Added `skyvern`, a REST client generated with oapi-codegen from the Skyvern API specification, version 1.0.0, OpenAPI 3.1.0, at https://api.skyvern.com/openapi.json. It covers tasks, agents, runs, browser sessions and profiles, credentials, scripts, schedules, tags, artifacts and audit exports.
- Number fields are `float64` instead of oapi-codegen's default `float32`.
- `make generate` downloads the current spec, converts unsupported schema forms for oapi-codegen, and regenerates the client. The spec is not committed.
