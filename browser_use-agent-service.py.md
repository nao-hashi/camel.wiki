## `log_response`

```mermaid
flowchart TD;
A("Begin: log_response");
B("End: log_response");
C["Utility function to log the model's response."];
D{"if: 'Success' in response.current_state.evaluation_previous_goal ?"};
E["emoji = '総'"];
F{"if: 'Failed' in response.current_state.evaluation_previous_goal ?"};
G["emoji = '笞'"];
H["emoji = '､ｷ'"];
I["logger.info(f'{emoji} Eval: {response.current_state.evaluation_previous_goal}')"];
J["logger.info(f'ｧ Memory: {response.current_state.memory}')"];
K["logger.info(f'識 Next goal: {response.current_state.next_goal}')"];
subgraph "Begin: for (i, action) in enumerate(response.action)"
L[/"Begin: for (i, action) in enumerate(response.action)"\];
M[\"End: for (i, action) in enumerate(response.action)"/];
N["logger.info(f'屏・・ Action {i + 1}/{len(response.action)}: {action.model_dump_json(exclude_unset=True)}')"];
end
A --> C;x
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
E --> I;
G --> I;
H --> I;
I --> J;
J --> K;
M --> B;
K --> L;
L --> N;
N --> M;
```

## `Agent.__init__`

```mermaid
flowchart TD;
A("Begin: Agent.__init__");
B("End: Agent.__init__");
C{"if: page_extraction_llm is None ?"};
D["page_extraction_llm = llm"];
E["self.task = task"];
F["self.llm = llm"];
G["self.controller = controller"];
H["self.sensitive_data = sensitive_data"];
I["self.settings = AgentSettings(use_vision=use_vision, use_vision_for_planner=use_vision_for_planner, save_conversation_path=save_conversation_path, save_conversation_path_encoding=save_conversation_path_encoding, max_failures=max_failures, retry_delay=retry_delay, override_system_message=override_system_message, extend_system_message=extend_system_message, max_input_tokens=max_input_tokens, validate_output=validate_output, message_context=message_context, generate_gif=generate_gif, available_file_paths=available_file_paths, include_attributes=include_attributes, max_actions_per_step=max_actions_per_step, tool_calling_method=tool_calling_method, page_extraction_llm=page_extraction_llm, planner_llm=planner_llm, planner_interval=planner_interval)"];
J["self.state = injected_agent_state or AgentState()"];
K["self._setup_action_models()"];
L["self._set_browser_use_version_and_source()"];
M["self.initial_actions = self._convert_initial_actions(initial_actions) if initial_actions else None"];
N["self._set_model_names()"];
O["self.available_actions = self.controller.registry.get_prompt_description()"];
P["self.tool_calling_method = self._set_tool_calling_method()"];
Q["self.settings.message_context = self._set_message_context()"];
R["self._message_manager = MessageManager(task=task, system_message=SystemPrompt(action_description=self.available_actions, max_actions_per_step=self.settings.max_actions_per_step, override_system_message=override_system_message, extend_system_message=extend_system_message).get_system_message(), settings=MessageManagerSettings(max_input_tokens=self.settings.max_input_tokens, include_attributes=self.settings.include_attributes, message_context=self.settings.message_context, sensitive_data=sensitive_data, available_file_paths=self.settings.available_file_paths), state=self.state.message_manager_state)"];
S["self.injected_browser = browser is not None"];
T["self.injected_browser_context = browser_context is not None"];
U["self.browser = browser if browser is not None else None if browser_context else Browser()"];
V{"if: browser_context ?"};
W["self.browser_context = browser_context"];
X{"if: self.browser ?"};
Y["self.browser_context = BrowserContext(browser=self.browser, config=self.browser.config.new_context_config)"];
Z["self.browser = Browser()"];
AA["self.browser_context = BrowserContext(browser=self.browser)"];
AB["self.register_new_step_callback = register_new_step_callback"];
AC["self.register_done_callback = register_done_callback"];
AD["self.register_external_agent_status_raise_error_callback = register_external_agent_status_raise_error_callback"];
AE["self.context = context"];
AF["self.telemetry = ProductTelemetry()"];
AG{"if: self.settings.save_conversation_path ?"};
AH["logger.info(f'Saving conversation to {self.settings.save_conversation_path}')"];
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E --> F;
F --> G;
G --> H;
H --> I;
I --> J;
J --> K;
K --> L;
L --> M;
M --> N;
N --> O;
O --> P;
P --> Q;
Q --> R;
R --> S;
S --> T;
T --> U;
U --> V;
V -->|"T"| W;
V -->|"F"| X;
X -->|"T"| Y;
X -->|"F"| Z;
Z --> AA;
W --> AB;
Y --> AB;
AA --> AB;
AB --> AC;
AC --> AD;
AD --> AE;
AE --> AF;
AF --> AG;
AG -->|"T"| AH;
AH --> B;
AG -->|"F"| B;
```

## `Agent._set_message_context`

```mermaid
flowchart TD;
A("Begin: Agent._set_message_context");
B("End: Agent._set_message_context");
C{"if: self.tool_calling_method == 'raw' ?"};
D{"if: self.settings.message_context ?"};
E["self.settings.message_context += f'\n\nAvailable actions: {self.available_actions}'"];
F["self.settings.message_context = f'Available actions: {self.available_actions}'"];
G("return: self.settings.message_context");
A --> C;
C -->|"T"| D;
D -->|"T"| E;
D -->|"F"| F;
E --> G;
F --> G;
C -->|"F"| G;
G --> B;
```

## `Agent._set_browser_use_version_and_source`

```mermaid
flowchart TD;
A("Begin: Agent._set_browser_use_version_and_source");
B("End: Agent._set_browser_use_version_and_source");
C["'Get the version and source of the browser-use package (git or pip in a nutshell)'"];
Q{"except Exception ?"};
R["version = 'unknown'"];
S["source = 'unknown'"];
T["logger.debug(f'Version: {version}, Source: {source}')"];
U["self.version = version"];
V["self.source = source"];
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F["repo_files = ['.git', 'README.md', 'docs', 'examples']"];
G["package_root = Path(__file__).parent.parent.parent"];
H{"if: all(Path(package_root / file).exists() for file in repo_files) ?"};
L{"except Exception ?"};
M["version = 'unknown'"];
N["source = 'git'"];
O["version = pkg_resources.get_distribution('browser-use').version"];
P["source = 'pip'"];
subgraph "Begin: try"
I[/"Begin: try"\];
J[\"End: try"/];
K["version = subprocess.check_output(['git', 'describe', '--tags']).decode('utf-8').strip()"];
end
end
A --> C;
E --> Q;
Q -->|"T"| R;
R --> S;
S --> T;
Q -->|"F"| T;
T --> U;
U --> V;
V --> B;
C --> D;
D --> F;
F --> G;
G --> H;
J --> L;
L -->|"T"| M;
M --> N;
L -->|"F"| N;
H -->|"F"| O;
O --> P;
N --> E;
P --> E;
H -->|"T"| I;
I --> K;
K --> J;
```

## `Agent._set_model_names`

```mermaid
flowchart TD;
A("Begin: Agent._set_model_names");
B("End: Agent._set_model_names");
C["self.chat_model_library = self.llm.__class__.__name__"];
D["self.model_name = 'Unknown'"];
E{"if: hasattr(self.llm, 'model_name') ?"};
F["model = self.llm.model_name"];
G["self.model_name = model if model is not None else 'Unknown'"];
H{"if: hasattr(self.llm, 'model') ?"};
I["model = self.llm.model"];
J["self.model_name = model if model is not None else 'Unknown'"];
K{"if: self.settings.planner_llm ?"};
L{"if: hasattr(self.settings.planner_llm, 'model_name') ?"};
M["self.planner_model_name = self.settings.planner_llm.model_name"];
N{"if: hasattr(self.settings.planner_llm, 'model') ?"};
O["self.planner_model_name = self.settings.planner_llm.model"];
P["self.planner_model_name = 'Unknown'"];
Q["self.planner_model_name = None"];
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
E -->|"F"| H;
H -->|"T"| I;
I --> J;
G --> K;
J --> K;
H -->|"F"| K;
K -->|"T"| L;
L -->|"T"| M;
L -->|"F"| N;
N -->|"T"| O;
N -->|"F"| P;
K -->|"F"| Q;
M --> B;
O --> B;
P --> B;
Q --> B;
```

## `Agent._setup_action_models`

```mermaid
flowchart TD;
A("Begin: Agent._setup_action_models");
B("End: Agent._setup_action_models");
C["Setup dynamic action models from controller's registry"];
D["self.ActionModel = self.controller.registry.create_action_model()"];
E["self.AgentOutput = AgentOutput.type_with_custom_actions(self.ActionModel)"];
F["self.DoneActionModel = self.controller.registry.create_action_model(include_actions=['done'])"];
G["self.DoneAgentOutput = AgentOutput.type_with_custom_actions(self.DoneActionModel)"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `Agent._set_tool_calling_method`

```mermaid
flowchart TD;
A("Begin: Agent._set_tool_calling_method");
B("End: Agent._set_tool_calling_method");
C["tool_calling_method = self.settings.tool_calling_method"];
D{"if: tool_calling_method == 'auto' ?"};
E{"if: self.model_name == 'deepseek-reasoner' or self.model_name.startswith('deepseek-r1') ?"};
F("return: 'raw'");
G{"if: self.chat_model_library == 'ChatGoogleGenerativeAI' ?"};
H("return: None");
I{"if: self.chat_model_library == 'ChatOpenAI' ?"};
J("return: 'function_calling'");
K{"if: self.chat_model_library == 'AzureChatOpenAI' ?"};
L("return: 'function_calling'");
M("return: None");
N("return: tool_calling_method");
A --> C;
C --> D;
D -->|"T"| E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
G -->|"F"| I;
I -->|"T"| J;
I -->|"F"| K;
K -->|"T"| L;
K -->|"F"| M;
D -->|"F"| N;
F --> B;
H --> B;
J --> B;
L --> B;
M --> B;
N --> B;
```

## `Agent.add_new_task`

```mermaid
flowchart TD;
A("Begin: Agent.add_new_task");
B("End: Agent.add_new_task");
C["self._message_manager.add_new_task(new_task)"];
A --> C;
C --> B;
```

## `Agent._make_history_item`

```mermaid
flowchart TD;
A("Begin: Agent._make_history_item");
B("End: Agent._make_history_item");
C["'Create and store history item'"];
D{"if: model_output ?"};
E["interacted_elements = AgentHistory.get_interacted_element(model_output, state.selector_map)"];
F["interacted_elements = [None]"];
G["state_history = BrowserStateHistory(url=state.url, title=state.title, tabs=state.tabs, interacted_element=interacted_elements, screenshot=state.screenshot)"];
H["history_item = AgentHistory(model_output=model_output, result=result, state=state_history, metadata=metadata)"];
I["self.state.history.history.append(history_item)"];
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
E --> G;
F --> G;
G --> H;
H --> I;
I --> B;
```

## `Agent._remove_think_tags`

```mermaid
flowchart TD;
A("Begin: Agent._remove_think_tags");
B("End: Agent._remove_think_tags");
C["'Remove think tags from text'"];
D("return: re.sub(self.THINK_TAGS, '', text)");
A --> C;
C --> D;
D --> B;
```

## `Agent._convert_input_messages`

```mermaid
flowchart TD;
A("Begin: Agent._convert_input_messages");
B("End: Agent._convert_input_messages");
C["'Convert input messages to the correct format'"];
D{"if: self.model_name == 'deepseek-reasoner' or self.model_name.startswith('deepseek-r1') ?"};
E("return: convert_input_messages(input_messages, self.model_name)");
F("return: input_messages");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
E --> B;
F --> B;
```

## `Agent._log_agent_run`

```mermaid
flowchart TD;
A("Begin: Agent._log_agent_run");
B("End: Agent._log_agent_run");
C["'Log the agent run'"];
D["logger.info(f'噫 Starting task: {self.task}')"];
E["logger.debug(f'Version: {self.version}, Source: {self.source}')"];
F["self.telemetry.capture(AgentRunTelemetryEvent(agent_id=self.state.agent_id, use_vision=self.settings.use_vision, task=self.task, model_name=self.model_name, chat_model_library=self.chat_model_library, version=self.version, source=self.source))"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `Agent.save_history`

```mermaid
flowchart TD;
A("Begin: Agent.save_history");
B("End: Agent.save_history");
C["'Save the history to a file'"];
D{"if: not file_path ?"};
E["file_path = 'AgentHistory.json'"];
F["self.state.history.save_to_file(file_path)"];
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| F;
F --> B;
```

## `Agent.pause`

```mermaid
flowchart TD;
A("Begin: Agent.pause");
B("End: Agent.pause");
C["'Pause the agent before the next step'"];
D["logger.info('売 pausing Agent ')"];
E["self.state.paused = True"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `Agent.resume`

```mermaid
flowchart TD;
A("Begin: Agent.resume");
B("End: Agent.resume");
C["'Resume the agent'"];
D["logger.info('笆ｶ・・Agent resuming')"];
E["self.state.paused = False"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `Agent.stop`

```mermaid
flowchart TD;
A("Begin: Agent.stop");
B("End: Agent.stop");
C["'Stop the agent'"];
D["logger.info('竢ｹ・・Agent stopping')"];
E["self.state.stopped = True"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `Agent._convert_initial_actions`

```mermaid
flowchart TD;
A("Begin: Agent._convert_initial_actions");
B("End: Agent._convert_initial_actions");
C["'Convert dictionary-based actions to ActionModel instances'"];
D["converted_actions = []"];
E["action_model = self.ActionModel"];
O("return: converted_actions");
subgraph "Begin: for action_dict in actions"
F[/"Begin: for action_dict in actions"\];
G[\"End: for action_dict in actions"/];
H["action_name = next(iter(action_dict))"];
I["params = action_dict[action_name]"];
J["action_info = self.controller.registry.registry.actions[action_name]"];
K["param_model = action_info.param_model"];
L["validated_params = param_model(**params)"];
M["action_model = self.ActionModel(**{action_name: validated_params})"];
N["converted_actions.append(action_model)"];
end
A --> C;
C --> D;
D --> E;
G --> O;
O --> B;
E --> F;
F --> H;
H --> I;
I --> J;
J --> K;
K --> L;
L --> M;
M --> N;
N --> G;
```

## `Agent.message_manager`

```mermaid
flowchart TD;
A("Begin: Agent.message_manager");
B("End: Agent.message_manager");
C("return: self._message_manager");
A --> C;
C --> B;
```