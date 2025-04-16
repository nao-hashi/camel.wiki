## `MessageManager.__init__`

```mermaid
flowchart TD;
A("Begin: MessageManager.__init__");
B("End: MessageManager.__init__");
C["self.task = task"];
D["self.settings = settings"];
E["self.state = state"];
F["self.system_prompt = system_message"];
G{"if: len(self.state.history.messages) == 0 ?"};
H["self._init_messages()"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G -->|"T"| H;
H --> B;
G -->|"F"| B;
```

## `MessageManager._init_messages`

```mermaid
flowchart TD;
A("Begin: MessageManager._init_messages");
B("End: MessageManager._init_messages");
C["'Initialize the message history with system message, context, task, and other initial messages'"];
D["self._add_message_with_tokens(self.system_prompt)"];
E{"if: self.settings.message_context ?"};
F["context_message = HumanMessage(content='Context for the task' + self.settings.message_context)"];
G["self._add_message_with_tokens(context_message)"];
H["task_message = HumanMessage(content=f'Your ultimate task is: {self.task}. If you achieved your ultimate task, stop everything and use the done action in the next step to complete the task. If not, continue as usual.')"];
I["self._add_message_with_tokens(task_message)"];
J{"if: self.settings.sensitive_data ?"};
K["info = f'Here are placeholders for sensitve data: {list(self.settings.sensitive_data.keys())}'"];
L["info += 'To use them, write <secret>the placeholder name</secret>'"];
M["info_message = HumanMessage(content=info)"];
N["self._add_message_with_tokens(info_message)"];
O["placeholder_message = HumanMessage(content='Example output:')"];
P["self._add_message_with_tokens(placeholder_message)"];
Q["tool_calls = [{'name': 'AgentOutput', 'args': {'current_state': {'evaluation_previous_goal': 'Success - I opend the first page', 'memory': 'Starting with the new task. I have completed 1/10 steps', 'next_goal': 'Click on company a'}, 'action': [{'click_element': {'index': 0}}]}, 'id': str(self.state.tool_id), 'type': 'tool_call'}]"];
R["example_tool_call = AIMessage(content='', tool_calls=tool_calls)"];
S["self._add_message_with_tokens(example_tool_call)"];
T["self.add_tool_message(content='Browser started')"];
U["placeholder_message = HumanMessage(content='[Your task history memory starts here]')"];
V["self._add_message_with_tokens(placeholder_message)"];
W{"if: self.settings.available_file_paths ?"};
X["filepaths_msg = HumanMessage(content=f'Here are file paths you can use: {self.settings.available_file_paths}')"];
Y["self._add_message_with_tokens(filepaths_msg)"];
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
G --> H;
E -->|"F"| H;
H --> I;
I --> J;
J -->|"T"| K;
K --> L;
L --> M;
M --> N;
N --> O;
J -->|"F"| O;
O --> P;
P --> Q;
Q --> R;
R --> S;
S --> T;
T --> U;
U --> V;
V --> W;
W -->|"T"| X;
X --> Y;
Y --> B;
W -->|"F"| B;
```

## `MessageManager.add_new_task`

```mermaid
flowchart TD;
A("Begin: MessageManager.add_new_task");
B("End: MessageManager.add_new_task");
C["content = f'Your new ultimate task is: {new_task}. Take the previous context into account and finish your new ultimate task. '"];
D["msg = HumanMessage(content=content)"];
E["self._add_message_with_tokens(msg)"];
F["self.task = new_task"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `MessageManager.add_state_message`

```mermaid
flowchart TD;
A("Begin: MessageManager.add_state_message");
B("End: MessageManager.add_state_message");
C["'Add browser state as human message'"];
D{"if: result ?"};
R["state_message = AgentMessagePrompt(state, result, include_attributes=self.settings.include_attributes, step_info=step_info).get_user_message(use_vision)"];
S["self._add_message_with_tokens(state_message)"];
subgraph "Begin: for r in result"
E[/"Begin: for r in result"\];
F[\"End: for r in result"/];
G{"if: r.include_in_memory ?"};
H{"if: r.extracted_content ?"};
I["msg = HumanMessage(content='Action result: ' + str(r.extracted_content))"];
J["self._add_message_with_tokens(msg)"];
K{"if: r.error ?"};
L{"if: r.error.endswith('\n') ?"};
M["r.error = r.error[:-1]"];
N["last_line = r.error.split('\n')[-1]"];
O["msg = HumanMessage(content='Action error: ' + last_line)"];
P["self._add_message_with_tokens(msg)"];
Q["result = None"];
end
A --> C;
C --> D;
F --> R;
D -->|"F"| R;
R --> S;
S --> B;
D -->|"T"| E;
E --> G;
G -->|"T"| H;
H -->|"T"| I;
I --> J;
J --> K;
H -->|"F"| K;
K -->|"T"| L;
L -->|"T"| M;
M --> N;
L -->|"F"| N;
N --> O;
O --> P;
P --> Q;
K -->|"F"| Q;
Q --> F;
G -->|"F"| F;
```

## `MessageManager.add_model_output`

```mermaid
flowchart TD;
A("Begin: MessageManager.add_model_output");
B("End: MessageManager.add_model_output");
C["'Add model output as AI message'"];
D["tool_calls = [{'name': 'AgentOutput', 'args': model_output.model_dump(mode='json', exclude_unset=True), 'id': str(self.state.tool_id), 'type': 'tool_call'}]"];
E["msg = AIMessage(content='', tool_calls=tool_calls)"];
F["self._add_message_with_tokens(msg)"];
G["self.add_tool_message(content='')"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `MessageManager.add_plan`

```mermaid
flowchart TD;
A("Begin: MessageManager.add_plan");
B("End: MessageManager.add_plan");
C{"if: plan ?"};
D["msg = AIMessage(content=plan)"];
E["self._add_message_with_tokens(msg, position)"];
A --> C;
C -->|"T"| D;
D --> E;
E --> B;
C -->|"F"| B;
```

## `MessageManager.get_messages`

```mermaid
flowchart TD;
A("Begin: MessageManager.get_messages");
B("End: MessageManager.get_messages");
C["'Get current message list, potentially trimmed to max tokens'"];
D["msg = [m.message for m in self.state.history.messages]"];
E["total_input_tokens = 0"];
F["logger.debug(f'Messages in history: {len(self.state.history.messages)}:')"];
K["logger.debug(f'Total input tokens: {total_input_tokens}')"];
L("return: msg");
subgraph "Begin: for m in self.state.history.messages"
G[/"Begin: for m in self.state.history.messages"\];
H[\"End: for m in self.state.history.messages"/];
I["total_input_tokens += m.metadata.tokens"];
J["logger.debug(f'{m.message.__class__.__name__} - Token count: {m.metadata.tokens}')"];
end
A --> C;
C --> D;
D --> E;
E --> F;
H --> K;
K --> L;
L --> B;
F --> G;
G --> I;
I --> J;
J --> H;
```

## `MessageManager._add_message_with_tokens`

```mermaid
flowchart TD;
A("Begin: MessageManager._add_message_with_tokens");
B("End: MessageManager._add_message_with_tokens");
C["'Add message with token count metadata\n\t\tposition: None for last, -1 for second last, etc.\n\t\t'"];
D{"if: self.settings.sensitive_data ?"};
E["message = self._filter_sensitive_data(message)"];
F["token_count = self._count_tokens(message)"];
G["metadata = MessageMetadata(tokens=token_count)"];
H["self.state.history.add_message(message, metadata, position)"];
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| F;
F --> G;
G --> H;
H --> B;
```

## `MessageManager._filter_sensitive_data`

```mermaid
flowchart TD;
A("Begin: MessageManager._filter_sensitive_data");
B("End: MessageManager._filter_sensitive_data");
C["'Filter out sensitive data from the message'"];
D{"if: not self.settings.sensitive_data ?"};
E("return: value");
K("return: value");
L{"if: isinstance(message.content, str) ?"};
M["message.content = replace_sensitive(message.content)"];
N{"if: isinstance(message.content, list) ?"};
T("return: message");
subgraph "Begin: for (key, val) in self.settings.sensitive_data.items()"
F[/"Begin: for (key, val) in self.settings.sensitive_data.items()"\];
G[\"End: for (key, val) in self.settings.sensitive_data.items()"/];
H{"if: not val ?"};
I["continue"];
J["value = value.replace(val, f'<secret>{key}</secret>')"];
end
subgraph "Begin: for (i, item) in enumerate(message.content)"
O[/"Begin: for (i, item) in enumerate(message.content)"\];
P[\"End: for (i, item) in enumerate(message.content)"/];
Q{"if: isinstance(item, dict) and 'text' in item ?"};
R["item['text'] = replace_sensitive(item['text'])"];
S["message.content[i] = item"];
end
A --> C;
C --> D;
D -->|"T"| E;
G --> K;
L -->|"T"| M;
L -->|"F"| N;
M --> T;
P --> T;
N -->|"F"| T;
T --> B;
D -->|"F"| F;
F --> H;
H -->|"T"| I;
I --> F;
H -->|"F"| J;
J --> G;
N -->|"T"| O;
O --> Q;
Q -->|"T"| R;
R --> S;
S --> P;
Q -->|"F"| P;
```

## `MessageManager._filter_sensitive_data.replace_sensitive`

```mermaid
flowchart TD;
A("Begin: MessageManager._filter_sensitive_data.replace_sensitive");
B("End: MessageManager._filter_sensitive_data.replace_sensitive");
C{"if: not self.settings.sensitive_data ?"};
D("return: value");
J("return: value");
subgraph "Begin: for (key, val) in self.settings.sensitive_data.items()"
E[/"Begin: for (key, val) in self.settings.sensitive_data.items()"\];
F[\"End: for (key, val) in self.settings.sensitive_data.items()"/];
G{"if: not val ?"};
H["continue"];
I["value = value.replace(val, f'<secret>{key}</secret>')"];
end
A --> C;
C -->|"T"| D;
F --> J;
J --> B;
C -->|"F"| E;
E --> G;
G -->|"T"| H;
H --> E;
G -->|"F"| I;
I --> F;
```

## `MessageManager._count_tokens`

```mermaid
flowchart TD;
A("Begin: MessageManager._count_tokens");
B("End: MessageManager._count_tokens");
C["Count tokens in a message using the model's tokenizer"];
D["tokens = 0"];
E{"if: isinstance(message.content, list) ?"};
L["msg = message.content"];
M{"if: hasattr(message, 'tool_calls') ?"};
N["msg += str(message.tool_calls)"];
O["tokens += self._count_text_tokens(msg)"];
P("return: tokens");
subgraph "Begin: for item in message.content"
F[/"Begin: for item in message.content"\];
G[\"End: for item in message.content"/];
H{"if: 'image_url' in item ?"};
I["tokens += self.settings.image_tokens"];
J{"if: isinstance(item, dict) and 'text' in item ?"};
K["tokens += self._count_text_tokens(item['text'])"];
end
A --> C;
C --> D;
D --> E;
E -->|"F"| L;
L --> M;
M -->|"T"| N;
N --> O;
M -->|"F"| O;
G --> P;
O --> P;
P --> B;
E -->|"T"| F;
F --> H;
H -->|"T"| I;
H -->|"F"| J;
J -->|"T"| K;
I --> G;
K --> G;
J -->|"F"| G;
```

## `MessageManager._count_text_tokens`

```mermaid
flowchart TD;
A("Begin: MessageManager._count_text_tokens");
B("End: MessageManager._count_text_tokens");
C["'Count tokens in a text string'"];
D["tokens = len(text) // self.settings.estimated_characters_per_token"];
E("return: tokens");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `MessageManager.cut_messages`

```mermaid
flowchart TD;
A("Begin: MessageManager.cut_messages");
B("End: MessageManager.cut_messages");
C["'Get current message list, potentially trimmed to max tokens'"];
D["diff = self.state.history.current_tokens - self.settings.max_input_tokens"];
E{"if: diff <= 0 ?"};
F("return: None");
G["msg = self.state.history.messages[-1]"];
H{"if: isinstance(msg.message.content, list) ?"};
I["text = ''"];
T["msg.message.content = text"];
U["self.state.history.messages[-1] = msg"];
V{"if: diff <= 0 ?"};
W("return: None");
X["proportion_to_remove = diff / msg.metadata.tokens"];
Y{"if: proportion_to_remove > 0.99 ?"};
Z("raise ValueError(f'Max token limit reached - history is too long - reduce the system prompt or task. proportion_to_remove: {proportion_to_remove}')");
AA["logger.debug(f'Removing {proportion_to_remove * 100:.2f}% of the last message  {proportion_to_remove * msg.metadata.tokens:.2f} / {msg.metadata.tokens:.2f} tokens)')"];
AB["content = msg.message.content"];
AC["characters_to_remove = int(len(content) * proportion_to_remove)"];
AD["content = content[:-characters_to_remove]"];
AE["self.state.history.remove_last_state_message()"];
AF["msg = HumanMessage(content=content)"];
AG["self._add_message_with_tokens(msg)"];
AH["last_msg = self.state.history.messages[-1]"];
AI["logger.debug(f'Added message with {last_msg.metadata.tokens} tokens - total tokens now: {self.state.history.current_tokens}/{self.settings.max_input_tokens} - total messages: {len(self.state.history.messages)}')"];
subgraph "Begin: for item in msg.message.content"
J[/"Begin: for item in msg.message.content"\];
K[\"End: for item in msg.message.content"/];
L{"if: 'image_url' in item ?"};
M["msg.message.content.remove(item)"];
N["diff -= self.settings.image_tokens"];
O["msg.metadata.tokens -= self.settings.image_tokens"];
P["self.state.history.current_tokens -= self.settings.image_tokens"];
Q["logger.debug(f'Removed image with {self.settings.image_tokens} tokens - total tokens now: {self.state.history.current_tokens}/{self.settings.max_input_tokens}')"];
R{"if: 'text' in item and isinstance(item, dict) ?"};
S["text += item['text']"];
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
G --> H;
H -->|"T"| I;
K --> T;
T --> U;
U --> V;
H -->|"F"| V;
V -->|"T"| W;
V -->|"F"| X;
X --> Y;
Y -->|"T"| Z;
Y -->|"F"| AA;
AA --> AB;
AB --> AC;
AC --> AD;
AD --> AE;
AE --> AF;
AF --> AG;
AG --> AH;
AH --> AI;
AI --> B;
I --> J;
J --> L;
L -->|"T"| M;
M --> N;
N --> O;
O --> P;
P --> Q;
L -->|"F"| R;
R -->|"T"| S;
Q --> K;
S --> K;
R -->|"F"| K;
```

## `MessageManager._remove_last_state_message`

```mermaid
flowchart TD;
A("Begin: MessageManager._remove_last_state_message");
B("End: MessageManager._remove_last_state_message");
C["'Remove last state message from history'"];
D["self.state.history.remove_last_state_message()"];
A --> C;
C --> D;
D --> B;
```

## `MessageManager.add_tool_message`

```mermaid
flowchart TD;
A("Begin: MessageManager.add_tool_message");
B("End: MessageManager.add_tool_message");
C["'Add tool message to history'"];
D["msg = ToolMessage(content=content, tool_call_id=str(self.state.tool_id))"];
E["self.state.tool_id += 1"];
F["self._add_message_with_tokens(msg)"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```