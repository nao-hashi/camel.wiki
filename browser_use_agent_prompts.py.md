## `SystemPrompt.__init__`

```mermaid
flowchart TD;
A("Begin: SystemPrompt.__init__");
B("End: SystemPrompt.__init__");
C["self.default_action_description = action_description"];
D["self.max_actions_per_step = max_actions_per_step"];
E["prompt = ''"];
F{"if: override_system_message ?"};
G["prompt = override_system_message"];
H["self._load_prompt_template()"];
I["prompt = self.prompt_template.format(max_actions=self.max_actions_per_step)"];
J{"if: extend_system_message ?"};
K["prompt += f'\n{extend_system_message}'"];
L["self.system_message = SystemMessage(content=prompt)"];
A --> C;
C --> D;
D --> E;
E --> F;
F -->|"T"| G;
F -->|"F"| H;
H --> I;
G --> J;
I --> J;
J -->|"T"| K;
K --> L;
J -->|"F"| L;
L --> B;
```

## `SystemPrompt._load_prompt_template`

```mermaid
flowchart TD;
A("Begin: SystemPrompt._load_prompt_template");
B("End: SystemPrompt._load_prompt_template");
C["'Load the prompt template from the markdown file.'"];
I{"except Exception as e ?"};
J("raise RuntimeError(f'Failed to load system prompt template: {e}')");
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
subgraph "Begin: with importlib.resources.files('browser_use.agent').joinpath('system_prompt.md').open('r')"
F[/"Begin: with importlib.resources.files('browser_use.agent').joinpath('system_prompt.md').open('r')"\];
G[\"End: with importlib.resources.files('browser_use.agent').joinpath('system_prompt.md').open('r')"/];
H["self.prompt_template = f.read()"];
end
end
A --> C;
E --> I;
I -->|"T"| J;
J --> B;
I -->|"F"| B;
C --> D;
G --> E;
D --> F;
F --> H;
H --> G;
```

## `SystemPrompt.get_system_message`

```mermaid
flowchart TD;
A("Begin: SystemPrompt.get_system_message");
B("End: SystemPrompt.get_system_message");
C["\n\t\tGet the system prompt for the agent.\n\n\t\tReturns:\n\t\t    SystemMessage: Formatted system prompt\n\t\t"];
D("return: self.system_message");
A --> C;
C --> D;
D --> B;
```

## `AgentMessagePrompt.__init__`

```mermaid
flowchart TD;
A("Begin: AgentMessagePrompt.__init__");
B("End: AgentMessagePrompt.__init__");
C["self.state = state"];
D["self.result = result"];
E["self.include_attributes = include_attributes"];
F["self.step_info = step_info"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `AgentMessagePrompt.get_user_message`

```mermaid
flowchart TD;
A("Begin: AgentMessagePrompt.get_user_message");
B("End: AgentMessagePrompt.get_user_message");
C["elements_text = self.state.element_tree.clickable_elements_to_string(include_attributes=self.include_attributes)"];
D["has_content_above = (self.state.pixels_above or 0) > 0"];
E["has_content_below = (self.state.pixels_below or 0) > 0"];
F{"if: elements_text != '' ?"};
G{"if: has_content_above ?"};
H["elements_text = f'... {self.state.pixels_above} pixels above - scroll or extract content to see more ...\n{elements_text}'"];
I["elements_text = f'[Start of page]\n{elements_text}'"];
J{"if: has_content_below ?"};
K["elements_text = f'{elements_text}\n... {self.state.pixels_below} pixels below - scroll or extract content to see more ...'"];
L["elements_text = f'{elements_text}\n[End of page]'"];
M["elements_text = 'empty page'"];
N{"if: self.step_info ?"};
O["step_info_description = f'Current step: {self.step_info.step_number + 1}/{self.step_info.max_steps}'"];
P["step_info_description = ''"];
Q["time_str = datetime.now().strftime('%Y-%m-%d %H:%M')"];
R["step_info_description += f'Current date and time: {time_str}'"];
S["state_description = f'\n[Task history memory ends]\n[Current state starts here]\nThe following is one-time information - if you need to remember it write it to memory:\nCurrent url: {self.state.url}\nAvailable tabs:\n{self.state.tabs}\nInteractive elements from top layer of the current page inside the viewport:\n{elements_text}\n{step_info_description}\n'"];
T{"if: self.result ?"};
AB{"if: self.state.screenshot and use_vision == True ?"};
AC("return: HumanMessage(content=[{'type': 'text', 'text': state_description}, {'type': 'image_url', 'image_url': {'url': f'data:image/png;base64,{self.state.screenshot}'}}])");
AD("return: HumanMessage(content=state_description)");
subgraph "Begin: for (i, result) in enumerate(self.result)"
U[/"Begin: for (i, result) in enumerate(self.result)"\];
V[\"End: for (i, result) in enumerate(self.result)"/];
W{"if: result.extracted_content ?"};
X["state_description += f'\nAction result {i + 1}/{len(self.result)}: {result.extracted_content}'"];
Y{"if: result.error ?"};
Z["error = result.error.split('\n')[-1]"];
AA["state_description += f'\nAction error {i + 1}/{len(self.result)}: ...{error}'"];
end
A --> C;
C --> D;
D --> E;
E --> F;
F -->|"T"| G;
G -->|"T"| H;
G -->|"F"| I;
H --> J;
I --> J;
J -->|"T"| K;
J -->|"F"| L;
F -->|"F"| M;
K --> N;
L --> N;
M --> N;
N -->|"T"| O;
N -->|"F"| P;
O --> Q;
P --> Q;
Q --> R;
R --> S;
S --> T;
V --> AB;
T -->|"F"| AB;
AB -->|"T"| AC;
AB -->|"F"| AD;
AD --> B;
T -->|"T"| U;
U --> W;
W -->|"T"| X;
X --> Y;
W -->|"F"| Y;
Y -->|"T"| Z;
Z --> AA;
AA --> V;
Y -->|"F"| V;
```

## `PlannerPrompt.get_system_message`

```mermaid
flowchart TD;
A("Begin: PlannerPrompt.get_system_message");
B("End: PlannerPrompt.get_system_message");
C("return: SystemMessage(content='You are a planning agent that helps break down tasks into smaller steps and reason about the current state.\nYour role is to:\n...')");
A --> C;
C --> B;
```