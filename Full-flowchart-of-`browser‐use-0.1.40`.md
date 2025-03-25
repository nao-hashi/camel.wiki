## `BaseTelemetryEvent.name`

```mermaid
flowchart TD;
A("Begin: BaseTelemetryEvent.name");
B("End: BaseTelemetryEvent.name");
A --> B;
```

## `BaseTelemetryEvent.properties`

```mermaid
flowchart TD;
A("Begin: BaseTelemetryEvent.properties");
B("End: BaseTelemetryEvent.properties");
C("return: {k: v for k, v in asdict(self).items() if k != 'name'}");
A --> C;
C --> B;
```

## `ProductTelemetry.__init__`

```mermaid
flowchart TD;
A("Begin: ProductTelemetry.__init__");
B("End: ProductTelemetry.__init__");
C["telemetry_disabled = os.getenv('ANONYMIZED_TELEMETRY', 'true').lower() == 'false'"];
D["self.debug_logging = os.getenv('BROWSER_USE_LOGGING_LEVEL', 'info').lower() == 'debug'"];
E{"if: telemetry_disabled ?"};
F["self._posthog_client = None"];
G["logging.info('Anonymized telemetry enabled. See https://docs.browser-use.com/development/telemetry for more information.')"];
H["self._posthog_client = Posthog(project_api_key=self.PROJECT_API_KEY, host=self.HOST, disable_geoip=False)"];
I{"if: not self.debug_logging ?"};
J["posthog_logger = logging.getLogger('posthog')"];
K["posthog_logger.disabled = True"];
L{"if: self._posthog_client is None ?"};
M["logger.debug('Telemetry disabled')"];
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
G --> H;
H --> I;
I -->|"T"| J;
J --> K;
F --> L;
K --> L;
I -->|"F"| L;
L -->|"T"| M;
M --> B;
L -->|"F"| B;
```

## `ProductTelemetry.capture`

```mermaid
flowchart TD;
A("Begin: ProductTelemetry.capture");
B("End: ProductTelemetry.capture");
C{"if: self._posthog_client is None ?"};
D("return: ");
E{"if: self.debug_logging ?"};
F["logger.debug(f'Telemetry event: {event.name} {event.properties}')"];
G["self._direct_capture(event)"];
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
F --> G;
E -->|"F"| G;
G --> B;
```

## `ProductTelemetry._direct_capture`

```mermaid
flowchart TD;
A("Begin: ProductTelemetry._direct_capture");
B("End: ProductTelemetry._direct_capture");
C["'\n\t\tShould not be thread blocking because posthog magically handles it\n\t\t'"];
D{"if: self._posthog_client is None ?"};
E("return: ");
I{"except Exception as e ?"};
J["logger.error(f'Failed to send telemetry event {event.name}: {e}')"];
subgraph "Begin: try"
F[/"Begin: try"\];
G[\"End: try"/];
H["self._posthog_client.capture(self.user_id, event.name, {**event.properties, **POSTHOG_EVENT_SETTINGS})"];
end
A --> C;
C --> D;
D -->|"T"| E;
G --> I;
I -->|"T"| J;
J --> B;
I -->|"F"| B;
D -->|"F"| F;
F --> H;
H --> G;
```

## `ProductTelemetry.user_id`

```mermaid
flowchart TD;
A("Begin: ProductTelemetry.user_id");
B("End: ProductTelemetry.user_id");
C{"if: self._curr_user_id ?"};
D("return: self._curr_user_id");
Q{"except Exception ?"};
R["self._curr_user_id = 'UNKNOWN_USER_ID'"];
S("return: self._curr_user_id");
subgraph "Begin: try"
E[/"Begin: try"\];
F[\"End: try"/];
G{"if: not os.path.exists(self.USER_ID_PATH) ?"};
H["os.makedirs(os.path.dirname(self.USER_ID_PATH), exist_ok=True)"];
M["self._curr_user_id = new_user_id"];
subgraph "Begin: with open(self.USER_ID_PATH, 'w')"
I[/"Begin: with open(self.USER_ID_PATH, 'w')"\];
J[\"End: with open(self.USER_ID_PATH, 'w')"/];
K["new_user_id = str(uuid.uuid4())"];
L["f.write(new_user_id)"];
end
subgraph "Begin: with open(self.USER_ID_PATH, 'r')"
N[/"Begin: with open(self.USER_ID_PATH, 'r')"\];
O[\"End: with open(self.USER_ID_PATH, 'r')"/];
P["self._curr_user_id = f.read()"];
end
end
A --> C;
C -->|"T"| D;
F --> Q;
Q -->|"T"| R;
R --> S;
Q -->|"F"| S;
S --> B;
C -->|"F"| E;
E --> G;
G -->|"T"| H;
J --> M;
M --> F;
O --> F;
H --> I;
I --> K;
K --> L;
L --> J;
G -->|"F"| N;
N --> P;
P --> O;
```

## `Browser.__init__`

```mermaid
flowchart TD;
A("Begin: Browser.__init__");
B("End: Browser.__init__");
C["logger.debug('Initializing new browser')"];
D["self.config = config"];
E["self.playwright: Playwright | None = None"];
F["self.playwright_browser: PlaywrightBrowser | None = None"];
G["self.disable_security_args = []"];
H{"if: self.config.disable_security ?"};
I["self.disable_security_args = ['--disable-web-security', '--disable-site-isolation-trials', '--disable-features=IsolateOrigins,site-per-process']"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> H;
H -->|"T"| I;
I --> B;
H -->|"F"| B;
```

## `Browser.__del__`

```mermaid
flowchart TD;
A("Begin: Browser.__del__");
B("End: Browser.__del__");
C["'Async cleanup when object is destroyed'"];
K{"except Exception as e ?"};
L["logger.debug(f'Failed to cleanup browser in destructor: {e}')"];
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F{"if: self.playwright_browser or self.playwright ?"};
G["loop = asyncio.get_running_loop()"];
H{"if: loop.is_running() ?"};
I["loop.create_task(self.close())"];
J["asyncio.run(self.close())"];
end
A --> C;
E --> K;
K -->|"T"| L;
L --> B;
K -->|"F"| B;
C --> D;
D --> F;
F -->|"T"| G;
G --> H;
H -->|"T"| I;
H -->|"F"| J;
I --> E;
J --> E;
F -->|"F"| E;
```

## `BrowserStateHistory.to_dict`

```mermaid
flowchart TD;
A("Begin: BrowserStateHistory.to_dict");
B("End: BrowserStateHistory.to_dict");
C["data = {}"];
D["data['tabs'] = [tab.model_dump() for tab in self.tabs]"];
E["data['screenshot'] = self.screenshot"];
F["data['interacted_element'] = [el.to_dict() if el else None for el in self.interacted_element]"];
G["data['url'] = self.url"];
H["data['title'] = self.title"];
I("return: data");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> H;
H --> I;
I --> B;
```

## `BrowserContext.__init__`

```mermaid
flowchart TD;
A("Begin: BrowserContext.__init__");
B("End: BrowserContext.__init__");
C["self.context_id = str(uuid.uuid4())"];
D["logger.debug(f'Initializing new browser context with id: {self.context_id}')"];
E["self.config = config"];
F["self.browser = browser"];
G["self.state = state or BrowserContextState()"];
H["self.session: BrowserSession | None = None"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> H;
H --> B;
```

## `BrowserContext.__del__`

```mermaid
flowchart TD;
A("Begin: BrowserContext.__del__");
B("End: BrowserContext.__del__");
C["'Cleanup when object is destroyed'"];
D{"if: not self.config._force_keep_context_alive and self.session is not None ?"};
E["logger.debug('BrowserContext was not properly closed before destruction')"];
L{"except Exception as e ?"};
M["logger.warning(f'Failed to force close browser context: {e}')"];
subgraph "Begin: try"
F[/"Begin: try"\];
G[\"End: try"/];
H{"if: hasattr(self.session.context, '_impl_obj') ?"};
I["asyncio.run(self.session.context._impl_obj.close())"];
J["self.session = None"];
K["gc.collect()"];
end
A --> C;
C --> D;
D -->|"T"| E;
G --> L;
L -->|"T"| M;
M --> B;
L -->|"F"| B;
D -->|"F"| B;
E --> F;
F --> H;
H -->|"T"| I;
I --> J;
H -->|"F"| J;
J --> K;
K --> G;
```

## `BrowserContext._add_new_page_listener`

```mermaid
flowchart TD;
A("Begin: BrowserContext._add_new_page_listener");
B("End: BrowserContext._add_new_page_listener");
C{"if: self.browser.config.cdp_url ?"};
D["await page.reload()"];
E["await page.wait_for_load_state()"];
F["logger.debug(f'New page opened: {page.url}')"];
G{"if: self.session is not None ?"};
H["self.state.target_id = None"];
I["self._page_event_handler = on_page"];
J["context.on('page', on_page)"];
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E --> F;
F --> G;
G -->|"T"| H;
H --> I;
G -->|"F"| I;
I --> J;
J --> B;
```

## `BrowserContext._is_url_allowed`

```mermaid
flowchart TD;
A("Begin: BrowserContext._is_url_allowed");
B("End: BrowserContext._is_url_allowed");
C["'Check if a URL is allowed based on the whitelist configuration.'"];
D{"if: not self.config.allowed_domains ?"};
E("return: True");
M{"except Exception as e ?"};
N["logger.error(f'Error checking URL allowlist: {str(e)}')"];
O("return: False");
subgraph "Begin: try"
F[/"Begin: try"\];
G[\"End: try"/];
H["parsed_url = urlparse(url)"];
I["domain = parsed_url.netloc.lower()"];
J{"if: ':' in domain ?"};
K["domain = domain.split(':')[0]"];
L("return: any(domain == allowed_domain.lower() or domain.endswith('.' + allowed_domain.lower()) for allowed_domain in self.config.allowed_domains)");
end
A --> C;
C --> D;
D -->|"T"| E;
G --> M;
M -->|"T"| N;
N --> O;
O --> B;
M -->|"F"| B;
D -->|"F"| F;
F --> H;
H --> I;
I --> J;
J -->|"T"| K;
K --> L;
J -->|"F"| L;
L --> G;
```

## `BrowserContext._convert_simple_xpath_to_css_selector`

```mermaid
flowchart TD;
A("Begin: BrowserContext._convert_simple_xpath_to_css_selector");
B("End: BrowserContext._convert_simple_xpath_to_css_selector");
C["'Converts simple XPath expressions to CSS selectors.'"];
D{"if: not xpath ?"};
E("return: ''");
F["xpath = xpath.lstrip('/')"];
G["parts = xpath.split('/')"];
H["css_parts = []"];
AG["base_selector = ' > '.join(css_parts)"];
AH("return: base_selector");
subgraph "Begin: for part in parts"
I[/"Begin: for part in parts"\];
J[\"End: for part in parts"/];
K{"if: not part ?"};
L["continue"];
M{"if: '[' in part ?"};
N["base_part = part[:part.find('[')]"];
O["index_part = part[part.find('['):]"];
P["indices = [i.strip('[]') for i in index_part.split(']')[:-1]]"];
AE["css_parts.append(base_part)"];
AF["css_parts.append(part)"];
subgraph "Begin: for idx in indices"
Q[/"Begin: for idx in indices"\];
R[\"End: for idx in indices"/];
AC{"except ValueError ?"};
AD["continue"];
subgraph "Begin: try"
S[/"Begin: try"\];
T[\"End: try"/];
U{"if: idx.isdigit() ?"};
V["index = int(idx) - 1"];
W["base_part += f':nth-of-type({index + 1})'"];
X{"if: idx == 'last()' ?"};
Y["base_part += ':last-of-type'"];
Z{"if: 'position()' in idx ?"};
AA{"if: '>1' in idx ?"};
AB["base_part += ':nth-of-type(n+2)'"];
end
end
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F --> G;
G --> H;
J --> AG;
AG --> AH;
AH --> B;
H --> I;
I --> K;
K -->|"T"| L;
L --> I;
K -->|"F"| M;
M -->|"T"| N;
N --> O;
O --> P;
R --> AE;
M -->|"F"| AF;
AE --> J;
AF --> J;
P --> Q;
T --> AC;
AC -->|"T"| AD;
AD --> Q;
AD --> R;
AC -->|"F"| R;
Q --> S;
S --> U;
U -->|"T"| V;
V --> W;
U -->|"F"| X;
X -->|"T"| Y;
X -->|"F"| Z;
Z -->|"T"| AA;
AA -->|"T"| AB;
W --> T;
Y --> T;
AB --> T;
AA -->|"F"| T;
Z -->|"F"| T;
```

## `BrowserContext._enhanced_css_selector_for_element`

```mermaid
flowchart TD;
A("Begin: BrowserContext._enhanced_css_selector_for_element");
B("End: BrowserContext._enhanced_css_selector_for_element");
C["'\n\t\tCreates a CSS selector for a DOM element, handling various edge cases and special characters.\n\n\t\tArgs:\n\t\t        element: The DOM element to create a selector for\n\n\t\tReturns:\n\t\t        A valid CSS selector string\n\t\t'"];
AL{"except Exception ?"};
AM["tag_name = element.tag_name or '*'"];
AN("return: f"{tag_name}[highlight_index='{element.highlight_index}']"");
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F["css_selector = cls._convert_simple_xpath_to_css_selector(element.xpath)"];
G{"if: 'class' in element.attributes and element.attributes['class'] and include_dynamic_attributes ?"};
H["valid_class_name_pattern = re.compile('^[a-zA-Z_][a-zA-Z0-9_-]*$')"];
I["classes = element.attributes['class'].split()"];
Q["SAFE_ATTRIBUTES = {'id', 'name', 'type', 'placeholder', 'aria-label', 'aria-labelledby', 'aria-describedby', 'role', 'for', 'autocomplete', 'required', 'readonly', 'alt', 'title', 'src', 'href', 'target'}"];
R{"if: include_dynamic_attributes ?"};
S["dynamic_attributes = {'data-id', 'data-qa', 'data-cy', 'data-testid'}"];
T["SAFE_ATTRIBUTES.update(dynamic_attributes)"];
AK("return: css_selector");
subgraph "Begin: for class_name in classes"
J[/"Begin: for class_name in classes"\];
K[\"End: for class_name in classes"/];
L{"if: not class_name.strip() ?"};
M["continue"];
N{"if: valid_class_name_pattern.match(class_name) ?"};
O["css_selector += f'.{class_name}'"];
P["continue"];
end
subgraph "Begin: for (attribute, value) in element.attributes.items()"
U[/"Begin: for (attribute, value) in element.attributes.items()"\];
V[\"End: for (attribute, value) in element.attributes.items()"/];
W{"if: attribute == 'class' ?"};
X["continue"];
Y{"if: not attribute.strip() ?"};
Z["continue"];
AA{"if: attribute not in SAFE_ATTRIBUTES ?"};
AB["continue"];
AC["safe_attribute = attribute.replace(':', '\\:')"];
AD{"if: value == '' ?"};
AE["css_selector += f'[{safe_attribute}]'"];
AF{"if: any(char in value for char in '"\'<>`\n\r\t') ?"};
AG["collapsed_value = re.sub('\\s+', ' ', value).strip()"];
AH["safe_value = collapsed_value.replace('"', '\\"')"];
AI["css_selector += f'[{safe_attribute}*="{safe_value}"]'"];
AJ["css_selector += f'[{safe_attribute}="{value}"]'"];
end
end
A --> C;
E --> AL;
AL -->|"T"| AM;
AM --> AN;
AN --> B;
AL -->|"F"| B;
C --> D;
D --> F;
F --> G;
G -->|"T"| H;
H --> I;
K --> Q;
G -->|"F"| Q;
Q --> R;
R -->|"T"| S;
S --> T;
V --> AK;
AK --> E;
I --> J;
J --> L;
L -->|"T"| M;
M --> J;
L -->|"F"| N;
N -->|"T"| O;
N -->|"F"| P;
P --> J;
O --> K;
P --> K;
T --> U;
R -->|"F"| U;
U --> W;
W -->|"T"| X;
X --> U;
W -->|"F"| Y;
Y -->|"T"| Z;
Z --> U;
Y -->|"F"| AA;
AA -->|"T"| AB;
AB --> U;
AA -->|"F"| AC;
AC --> AD;
AD -->|"T"| AE;
AD -->|"F"| AF;
AF -->|"T"| AG;
AG --> AH;
AH --> AI;
AF -->|"F"| AJ;
AE --> V;
AI --> V;
AJ --> V;
```

## `ElementTreeSerializer.dom_element_node_to_json`

```mermaid
flowchart TD;
A("Begin: ElementTreeSerializer.dom_element_node_to_json");
B("End: ElementTreeSerializer.dom_element_node_to_json");
C{"if: isinstance(node, DOMTextNode) ?"};
D("return: {'type': 'text', 'text': node.text}");
E{"if: isinstance(node, DOMElementNode) ?"};
F("return: {'type': 'element', 'tag_name': node.tag_name, 'attributes': node.attributes, 'highlight_index': node.highlight_index, 'children': [node_to_dict(child) for child in node.children]}");
G("return: {}");
H("return: node_to_dict(element_tree)");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
H --> B;
```

## `ElementTreeSerializer.dom_element_node_to_json.node_to_dict`

```mermaid
flowchart TD;
A("Begin: ElementTreeSerializer.dom_element_node_to_json.node_to_dict");
B("End: ElementTreeSerializer.dom_element_node_to_json.node_to_dict");
C{"if: isinstance(node, DOMTextNode) ?"};
D("return: {'type': 'text', 'text': node.text}");
E{"if: isinstance(node, DOMElementNode) ?"};
F("return: {'type': 'element', 'tag_name': node.tag_name, 'attributes': node.attributes, 'highlight_index': node.highlight_index, 'children': [node_to_dict(child) for child in node.children]}");
G("return: {}");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
G --> B;
```

## `test_take_full_page_screenshot`

```mermaid
flowchart TD;
A("Begin: test_take_full_page_screenshot");
B("End: test_take_full_page_screenshot");
C["browser.go_to_url('https://example.com')"];
D["screenshot_b64 = browser.take_screenshot(full_page=True)"];
H{"except Exception as e ?"};
I["pytest.fail(f'Failed to decode base64 screenshot: {str(e)}')"];
subgraph "Begin: try"
E[/"Begin: try"\];
F[\"End: try"/];
G["base64.b64decode(screenshot_b64)"];
end
A --> C;
C --> D;
F --> H;
H -->|"T"| I;
I --> B;
H -->|"F"| B;
D --> E;
E --> G;
G --> F;
```

## `create_history_gif`

```mermaid
flowchart TD;
A("Begin: create_history_gif");
B("End: create_history_gif");
C["Create a GIF from the agent's history with overlaid task and goal text."];
D{"if: not history.history ?"};
E["logger.warning('No history to create GIF from')"];
F("return: ");
G["images = []"];
H{"if: not history.history or not history.history[0].state.screenshot ?"};
I["logger.warning('No history or first screenshot to create GIF from')"];
J("return: ");
AD{"except OSError ?"};
AE["regular_font = ImageFont.load_default()"];
AF["title_font = ImageFont.load_default()"];
AG["goal_font = regular_font"];
AH["logo = None"];
AI{"if: show_logo ?"};
AQ{"except Exception as e ?"};
AR["logger.warning(f'Could not load logo: {e}')"];
AS{"if: show_task and task ?"};
AT["task_frame = _create_task_frame(task, history.history[0].state.screenshot, title_font, regular_font, logo, line_spacing)"];
AU["images.append(task_frame)"];
BE{"if: images ?"};
BF["images[0].save(output_path, save_all=True, append_images=images[1:], duration=duration, loop=0, optimize=False)"];
BG["logger.info(f'Created GIF at {output_path}')"];
BH["logger.warning('No images found in history to create GIF')"];
subgraph "Begin: try"
K[/"Begin: try"\];
L[\"End: try"/];
M["font_options = ['Helvetica', 'Arial', 'DejaVuSans', 'Verdana']"];
N["font_loaded = False"];
AB{"if: not font_loaded ?"};
AC("raise OSError('No preferred fonts found')");
subgraph "Begin: for font_name in font_options"
O[/"Begin: for font_name in font_options"\];
P[\"End: for font_name in font_options"/];
Z{"except OSError ?"};
AA["continue"];
subgraph "Begin: try"
Q[/"Begin: try"\];
R[\"End: try"/];
S{"if: platform.system() == 'Windows' ?"};
T["font_name = os.path.join(os.getenv('WIN_FONT_DIR', 'C:\\Windows\\Fonts'), font_name + '.ttf')"];
U["regular_font = ImageFont.truetype(font_name, font_size)"];
V["title_font = ImageFont.truetype(font_name, title_font_size)"];
W["goal_font = ImageFont.truetype(font_name, goal_font_size)"];
X["font_loaded = True"];
Y["break"];
end
end
end
subgraph "Begin: try"
AJ[/"Begin: try"\];
AK[\"End: try"/];
AL["logo = Image.open('./static/browser-use.png')"];
AM["logo_height = 150"];
AN["aspect_ratio = logo.width / logo.height"];
AO["logo_width = int(logo_height * aspect_ratio)"];
AP["logo = logo.resize((logo_width, logo_height), Image.Resampling.LANCZOS)"];
end
subgraph "Begin: for (i, item) in enumerate(history.history, 1)"
AV[/"Begin: for (i, item) in enumerate(history.history, 1)"\];
AW[\"End: for (i, item) in enumerate(history.history, 1)"/];
AX{"if: not item.state.screenshot ?"};
AY["continue"];
AZ["img_data = base64.b64decode(item.state.screenshot)"];
BA["image = Image.open(io.BytesIO(img_data))"];
BB{"if: show_goals and item.model_output ?"};
BC["image = _add_overlay_to_image(image=image, step_number=i, goal_text=item.model_output.current_state.next_goal, regular_font=regular_font, title_font=title_font, margin=margin, logo=logo)"];
BD["images.append(image)"];
end
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| G;
G --> H;
H -->|"T"| I;
I --> J;
L --> AD;
AD -->|"T"| AE;
AE --> AF;
AF --> AG;
AG --> AH;
AD -->|"F"| AH;
AH --> AI;
AK --> AQ;
AQ -->|"T"| AR;
AR --> AS;
AQ -->|"F"| AS;
AI -->|"F"| AS;
AS -->|"T"| AT;
AT --> AU;
AW --> BE;
BE -->|"T"| BF;
BF --> BG;
BE -->|"F"| BH;
BG --> B;
BH --> B;
H -->|"F"| K;
K --> M;
M --> N;
P --> AB;
AB -->|"T"| AC;
AC --> L;
AB -->|"F"| L;
N --> O;
R --> Z;
Z -->|"T"| AA;
AA --> O;
AA --> P;
Z -->|"F"| P;
O --> Q;
Q --> S;
S -->|"T"| T;
T --> U;
S -->|"F"| U;
U --> V;
V --> W;
W --> X;
X --> Y;
Y --> R;
AI -->|"T"| AJ;
AJ --> AL;
AL --> AM;
AM --> AN;
AN --> AO;
AO --> AP;
AP --> AK;
AU --> AV;
AS -->|"F"| AV;
AV --> AX;
AX -->|"T"| AY;
AY --> AV;
AX -->|"F"| AZ;
AZ --> BA;
BA --> BB;
BB -->|"T"| BC;
BC --> BD;
BB -->|"F"| BD;
BD --> AW;
```

## `_create_task_frame`

```mermaid
flowchart TD;
A("Begin: _create_task_frame");
B("End: _create_task_frame");
C["'Create initial frame showing the task.'"];
D["img_data = base64.b64decode(first_screenshot)"];
E["template = Image.open(io.BytesIO(img_data))"];
F["image = Image.new('RGB', template.size, (0, 0, 0))"];
G["draw = ImageDraw.Draw(image)"];
H["center_y = image.height // 2"];
I["margin = 140"];
J["max_width = image.width - 2 * margin"];
K["larger_font = ImageFont.truetype(regular_font.path, regular_font.size + 16)"];
L["wrapped_text = _wrap_text(task, larger_font, max_width)"];
M["line_height = larger_font.size * line_spacing"];
N["lines = wrapped_text.split('\n')"];
O["total_height = line_height * len(lines)"];
P["text_y = center_y - total_height / 2 + 50"];
W{"if: logo ?"};
X["logo_margin = 20"];
Y["logo_x = image.width - logo.width - logo_margin"];
Z["image.paste(logo, (logo_x, logo_margin), logo if logo.mode == 'RGBA' else None)"];
AA("return: image");
subgraph "Begin: for line in lines"
Q[/"Begin: for line in lines"\];
R[\"End: for line in lines"/];
S["line_bbox = draw.textbbox((0, 0), line, font=larger_font)"];
T["text_x = (image.width - (line_bbox[2] - line_bbox[0])) // 2"];
U["draw.text((text_x, text_y), line, font=larger_font, fill=(255, 255, 255))"];
V["text_y += line_height"];
end
A --> C;
C --> D;
D --> E;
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
R --> W;
W -->|"T"| X;
X --> Y;
Y --> Z;
Z --> AA;
W -->|"F"| AA;
AA --> B;
P --> Q;
Q --> S;
S --> T;
T --> U;
U --> V;
V --> R;
```

## `_add_overlay_to_image`

```mermaid
flowchart TD;
A("Begin: _add_overlay_to_image");
B("End: _add_overlay_to_image");
C["'Add step number and goal overlay to an image.'"];
D["image = image.convert('RGBA')"];
E["txt_layer = Image.new('RGBA', image.size, (0, 0, 0, 0))"];
F["draw = ImageDraw.Draw(txt_layer)"];
G{"if: display_step ?"};
H["step_text = str(step_number)"];
I["step_bbox = draw.textbbox((0, 0), step_text, font=title_font)"];
J["step_width = step_bbox[2] - step_bbox[0]"];
K["step_height = step_bbox[3] - step_bbox[1]"];
L["x_step = margin + 10"];
M["y_step = image.height - margin - step_height - 10"];
N["padding = 20"];
O["step_bg_bbox = (x_step - padding, y_step - padding, x_step + step_width + padding, y_step + step_height + padding)"];
P["draw.rounded_rectangle(step_bg_bbox, radius=15, fill=text_box_color)"];
Q["draw.text((x_step, y_step), step_text, font=title_font, fill=text_color)"];
R["max_width = image.width - 4 * margin"];
S["wrapped_goal = _wrap_text(goal_text, title_font, max_width)"];
T["goal_bbox = draw.multiline_textbbox((0, 0), wrapped_goal, font=title_font)"];
U["goal_width = goal_bbox[2] - goal_bbox[0]"];
V["goal_height = goal_bbox[3] - goal_bbox[1]"];
W["x_goal = (image.width - goal_width) // 2"];
X["y_goal = y_step - goal_height - padding * 4"];
Y["padding_goal = 25"];
Z["goal_bg_bbox = (x_goal - padding_goal, y_goal - padding_goal, x_goal + goal_width + padding_goal, y_goal + goal_height + padding_goal)"];
AA["draw.rounded_rectangle(goal_bg_bbox, radius=15, fill=text_box_color)"];
AB["draw.multiline_text((x_goal, y_goal), wrapped_goal, font=title_font, fill=text_color, align='center')"];
AC{"if: logo ?"};
AD["logo_layer = Image.new('RGBA', image.size, (0, 0, 0, 0))"];
AE["logo_margin = 20"];
AF["logo_x = image.width - logo.width - logo_margin"];
AG["logo_layer.paste(logo, (logo_x, logo_margin), logo if logo.mode == 'RGBA' else None)"];
AH["txt_layer = Image.alpha_composite(logo_layer, txt_layer)"];
AI["result = Image.alpha_composite(image, txt_layer)"];
AJ("return: result.convert('RGB')");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G -->|"T"| H;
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
G -->|"F"| R;
R --> S;
S --> T;
T --> U;
U --> V;
V --> W;
W --> X;
X --> Y;
Y --> Z;
Z --> AA;
AA --> AB;
AB --> AC;
AC -->|"T"| AD;
AD --> AE;
AE --> AF;
AF --> AG;
AG --> AH;
AH --> AI;
AC -->|"F"| AI;
AI --> AJ;
AJ --> B;
```

## `_wrap_text`

```mermaid
flowchart TD;
A("Begin: _wrap_text");
B("End: _wrap_text");
C["'\n\tWrap text to fit within a given width.\n\n\tArgs:\n\t    text: Text to wrap\n\t    font: Font to use for text\n\t    max_width: Maximum width in pixels\n\n\tReturns:\n\t    Wrapped text with newlines\n\t'"];
D["words = text.split()"];
E["lines = []"];
F["current_line = []"];
R{"if: current_line ?"};
S["lines.append(' '.join(current_line))"];
T("return: '\n'.join(lines)");
subgraph "Begin: for word in words"
G[/"Begin: for word in words"\];
H[\"End: for word in words"/];
I["current_line.append(word)"];
J["line = ' '.join(current_line)"];
K["bbox = font.getbbox(line)"];
L{"if: bbox[2] > max_width ?"};
M{"if: len(current_line) == 1 ?"};
N["lines.append(current_line.pop())"];
O["current_line.pop()"];
P["lines.append(' '.join(current_line))"];
Q["current_line = [word]"];
end
A --> C;
C --> D;
D --> E;
E --> F;
H --> R;
R -->|"T"| S;
S --> T;
R -->|"F"| T;
T --> B;
F --> G;
G --> I;
I --> J;
J --> K;
K --> L;
L -->|"T"| M;
M -->|"T"| N;
M -->|"F"| O;
O --> P;
P --> Q;
N --> H;
Q --> H;
L -->|"F"| H;
```

## `AgentStepInfo.is_last_step`

```mermaid
flowchart TD;
A("Begin: AgentStepInfo.is_last_step");
B("End: AgentStepInfo.is_last_step");
C["'Check if this is the last step'"];
D("return: self.step_number >= self.max_steps - 1");
A --> C;
C --> D;
D --> B;
```

## `StepMetadata.duration_seconds`

```mermaid
flowchart TD;
A("Begin: StepMetadata.duration_seconds");
B("End: StepMetadata.duration_seconds");
C["'Calculate step duration in seconds'"];
D("return: self.step_end_time - self.step_start_time");
A --> C;
C --> D;
D --> B;
```

## `AgentOutput.type_with_custom_actions`

```mermaid
flowchart TD;
A("Begin: AgentOutput.type_with_custom_actions");
B("End: AgentOutput.type_with_custom_actions");
C["'Extend actions with custom actions'"];
D["model_ = create_model('AgentOutput', __base__=AgentOutput, action=(list[custom_actions], Field(..., description='List of actions to execute', json_schema_extra={'min_items': 1})), __module__=AgentOutput.__module__)"];
E["model_.__doc__ = 'AgentOutput model with custom actions'"];
F("return: model_");
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `AgentHistory.get_interacted_element`

```mermaid
flowchart TD;
A("Begin: AgentHistory.get_interacted_element");
B("End: AgentHistory.get_interacted_element");
C["elements = []"];
K("return: elements");
subgraph "Begin: for action in model_output.action"
D[/"Begin: for action in model_output.action"\];
E[\"End: for action in model_output.action"/];
F["index = action.get_index()"];
G{"if: index and index in selector_map ?"};
H["el: DOMElementNode = selector_map[index]"];
I["elements.append(HistoryTreeProcessor.convert_dom_element_to_history_element(el))"];
J["elements.append(None)"];
end
A --> C;
E --> K;
K --> B;
C --> D;
D --> F;
F --> G;
G -->|"T"| H;
H --> I;
G -->|"F"| J;
I --> E;
J --> E;
```

## `AgentHistory.model_dump`

```mermaid
flowchart TD;
A("Begin: AgentHistory.model_dump");
B("End: AgentHistory.model_dump");
C["'Custom serialization handling circular references'"];
D["model_output_dump = None"];
E{"if: self.model_output ?"};
F["action_dump = [action.model_dump(exclude_none=True) for action in self.model_output.action]"];
G["model_output_dump = {'current_state': self.model_output.current_state.model_dump(), 'action': action_dump}"];
H("return: {'model_output': model_output_dump, 'result': [r.model_dump(exclude_none=True) for r in self.result], 'state': self.state.to_dict(), 'metadata': self.metadata.model_dump() if self.metadata else None}");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
G --> H;
E -->|"F"| H;
H --> B;
```

## `AgentHistoryList.total_duration_seconds`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.total_duration_seconds");
B("End: AgentHistoryList.total_duration_seconds");
C["'Get total duration of all steps in seconds'"];
D["total = 0.0"];
I("return: total");
subgraph "Begin: for h in self.history"
E[/"Begin: for h in self.history"\];
F[\"End: for h in self.history"/];
G{"if: h.metadata ?"};
H["total += h.metadata.duration_seconds"];
end
A --> C;
C --> D;
F --> I;
I --> B;
D --> E;
E --> G;
G -->|"T"| H;
H --> F;
G -->|"F"| F;
```

## `AgentHistoryList.total_input_tokens`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.total_input_tokens");
B("End: AgentHistoryList.total_input_tokens");
C["\n\t\tGet total tokens used across all steps.\n\t\tNote: These are from the approximate token counting of the message manager.\n\t\tFor accurate token counting, use tools like LangChain Smith or OpenAI's token counters.\n\t\t"];
D["total = 0"];
I("return: total");
subgraph "Begin: for h in self.history"
E[/"Begin: for h in self.history"\];
F[\"End: for h in self.history"/];
G{"if: h.metadata ?"};
H["total += h.metadata.input_tokens"];
end
A --> C;
C --> D;
F --> I;
I --> B;
D --> E;
E --> G;
G -->|"T"| H;
H --> F;
G -->|"F"| F;
```

## `AgentHistoryList.input_token_usage`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.input_token_usage");
B("End: AgentHistoryList.input_token_usage");
C["'Get token usage for each step'"];
D("return: [h.metadata.input_tokens for h in self.history if h.metadata]");
A --> C;
C --> D;
D --> B;
```

## `AgentHistoryList.__str__`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.__str__");
B("End: AgentHistoryList.__str__");
C["'Representation of the AgentHistoryList object'"];
D("return: f'AgentHistoryList(all_results={self.action_results()}, all_model_outputs={self.model_actions()})'");
A --> C;
C --> D;
D --> B;
```

## `AgentHistoryList.__repr__`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.__repr__");
B("End: AgentHistoryList.__repr__");
C["'Representation of the AgentHistoryList object'"];
D("return: self.__str__()");
A --> C;
C --> D;
D --> B;
```

## `AgentHistoryList.save_to_file`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.save_to_file");
B("End: AgentHistoryList.save_to_file");
C["'Save history to JSON file with proper serialization'"];
K{"except Exception as e ?"};
L("raise e");
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F["Path(filepath).parent.mkdir(parents=True, exist_ok=True)"];
G["data = self.model_dump()"];
subgraph "Begin: with open(filepath, 'w', encoding='utf-8')"
H[/"Begin: with open(filepath, 'w', encoding='utf-8')"\];
I[\"End: with open(filepath, 'w', encoding='utf-8')"/];
J["json.dump(data, f, indent=2)"];
end
end
A --> C;
E --> K;
K -->|"T"| L;
L --> B;
K -->|"F"| B;
C --> D;
D --> F;
F --> G;
I --> E;
G --> H;
H --> J;
J --> I;
```

## `AgentHistoryList.model_dump`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.model_dump");
B("End: AgentHistoryList.model_dump");
C["Custom serialization that properly uses AgentHistory's model_dump"];
D("return: {'history': [h.model_dump(**kwargs) for h in self.history]}");
A --> C;
C --> D;
D --> B;
```

## `AgentHistoryList.load_from_file`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.load_from_file");
B("End: AgentHistoryList.load_from_file");
C["'Load history from JSON file'"];
O["history = cls.model_validate(data)"];
P("return: history");
subgraph "Begin: with open(filepath, 'r', encoding='utf-8')"
D[/"Begin: with open(filepath, 'r', encoding='utf-8')"\];
E[\"End: with open(filepath, 'r', encoding='utf-8')"/];
F["data = json.load(f)"];
end
subgraph "Begin: for h in data['history']"
G[/"Begin: for h in data['history']"\];
H[\"End: for h in data['history']"/];
I{"if: h['model_output'] ?"};
J{"if: isinstance(h['model_output'], dict) ?"};
K["h['model_output'] = output_model.model_validate(h['model_output'])"];
L["h['model_output'] = None"];
M{"if: 'interacted_element' not in h['state'] ?"};
N["h['state']['interacted_element'] = None"];
end
A --> C;
H --> O;
O --> P;
P --> B;
C --> D;
D --> F;
F --> E;
E --> G;
G --> I;
I -->|"T"| J;
J -->|"T"| K;
J -->|"F"| L;
K --> M;
L --> M;
I -->|"F"| M;
M -->|"T"| N;
N --> H;
M -->|"F"| H;
```

## `AgentHistoryList.last_action`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.last_action");
B("End: AgentHistoryList.last_action");
C["'Last action in history'"];
D{"if: self.history and self.history[-1].model_output ?"};
E("return: self.history[-1].model_output.action[-1].model_dump(exclude_none=True)");
F("return: None");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F --> B;
```

## `AgentHistoryList.errors`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.errors");
B("End: AgentHistoryList.errors");
C["'Get all errors from history, with None for steps without errors'"];
D["errors = []"];
I("return: errors");
subgraph "Begin: for h in self.history"
E[/"Begin: for h in self.history"\];
F[\"End: for h in self.history"/];
G["step_errors = [r.error for r in h.result if r.error]"];
H["errors.append(step_errors[0] if step_errors else None)"];
end
A --> C;
C --> D;
F --> I;
I --> B;
D --> E;
E --> G;
G --> H;
H --> F;
```

## `AgentHistoryList.final_result`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.final_result");
B("End: AgentHistoryList.final_result");
C["'Final result from history'"];
D{"if: self.history and self.history[-1].result[-1].extracted_content ?"};
E("return: self.history[-1].result[-1].extracted_content");
F("return: None");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F --> B;
```

## `AgentHistoryList.is_done`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.is_done");
B("End: AgentHistoryList.is_done");
C["'Check if the agent is done'"];
D{"if: self.history and len(self.history[-1].result) > 0 ?"};
E["last_result = self.history[-1].result[-1]"];
F("return: last_result.is_done is True");
G("return: False");
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| G;
G --> B;
```

## `AgentHistoryList.is_successful`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.is_successful");
B("End: AgentHistoryList.is_successful");
C["'Check if the agent completed successfully - the agent decides in the last step if it was successful or not. None if not done yet.'"];
D{"if: self.history and len(self.history[-1].result) > 0 ?"};
E["last_result = self.history[-1].result[-1]"];
F{"if: last_result.is_done is True ?"};
G("return: last_result.success");
H("return: None");
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
F -->|"T"| G;
F -->|"F"| H;
D -->|"F"| H;
H --> B;
```

## `AgentHistoryList.has_errors`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.has_errors");
B("End: AgentHistoryList.has_errors");
C["'Check if the agent has any non-None errors'"];
D("return: any(error is not None for error in self.errors())");
A --> C;
C --> D;
D --> B;
```

## `AgentHistoryList.urls`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.urls");
B("End: AgentHistoryList.urls");
C["'Get all unique URLs from history'"];
D("return: [h.state.url if h.state.url is not None else None for h in self.history]");
A --> C;
C --> D;
D --> B;
```

## `AgentHistoryList.screenshots`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.screenshots");
B("End: AgentHistoryList.screenshots");
C["'Get all screenshots from history'"];
D("return: [h.state.screenshot if h.state.screenshot is not None else None for h in self.history]");
A --> C;
C --> D;
D --> B;
```

## `AgentHistoryList.action_names`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.action_names");
B("End: AgentHistoryList.action_names");
C["'Get all action names from history'"];
D["action_names = []"];
J("return: action_names");
subgraph "Begin: for action in self.model_actions()"
E[/"Begin: for action in self.model_actions()"\];
F[\"End: for action in self.model_actions()"/];
G["actions = list(action.keys())"];
H{"if: actions ?"};
I["action_names.append(actions[0])"];
end
A --> C;
C --> D;
F --> J;
J --> B;
D --> E;
E --> G;
G --> H;
H -->|"T"| I;
I --> F;
H -->|"F"| F;
```

## `AgentHistoryList.model_thoughts`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.model_thoughts");
B("End: AgentHistoryList.model_thoughts");
C["'Get all thoughts from history'"];
D("return: [h.model_output.current_state for h in self.history if h.model_output]");
A --> C;
C --> D;
D --> B;
```

## `AgentHistoryList.model_outputs`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.model_outputs");
B("End: AgentHistoryList.model_outputs");
C["'Get all model outputs from history'"];
D("return: [h.model_output for h in self.history if h.model_output]");
A --> C;
C --> D;
D --> B;
```

## `AgentHistoryList.model_actions`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.model_actions");
B("End: AgentHistoryList.model_actions");
C["'Get all actions from history'"];
D["outputs = []"];
M("return: outputs");
subgraph "Begin: for h in self.history"
E[/"Begin: for h in self.history"\];
F[\"End: for h in self.history"/];
G{"if: h.model_output ?"};
subgraph "Begin: for (action, interacted_element) in zip(h.model_output.action, h.state.interacted_element)"
H[/"Begin: for (action, interacted_element) in zip(h.model_output.action, h.state.interacted_element)"\];
I[\"End: for (action, interacted_element) in zip(h.model_output.action, h.state.interacted_element)"/];
J["output = action.model_dump(exclude_none=True)"];
K["output['interacted_element'] = interacted_element"];
L["outputs.append(output)"];
end
end
A --> C;
C --> D;
F --> M;
M --> B;
D --> E;
E --> G;
I --> F;
G -->|"F"| F;
G -->|"T"| H;
H --> J;
J --> K;
K --> L;
L --> I;
```

## `AgentHistoryList.action_results`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.action_results");
B("End: AgentHistoryList.action_results");
C["'Get all results from history'"];
D["results = []"];
H("return: results");
subgraph "Begin: for h in self.history"
E[/"Begin: for h in self.history"\];
F[\"End: for h in self.history"/];
G["results.extend([r for r in h.result if r])"];
end
A --> C;
C --> D;
F --> H;
H --> B;
D --> E;
E --> G;
G --> F;
```

## `AgentHistoryList.extracted_content`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.extracted_content");
B("End: AgentHistoryList.extracted_content");
C["'Get all extracted content from history'"];
D["content = []"];
H("return: content");
subgraph "Begin: for h in self.history"
E[/"Begin: for h in self.history"\];
F[\"End: for h in self.history"/];
G["content.extend([r.extracted_content for r in h.result if r.extracted_content])"];
end
A --> C;
C --> D;
F --> H;
H --> B;
D --> E;
E --> G;
G --> F;
```

## `AgentHistoryList.model_actions_filtered`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.model_actions_filtered");
B("End: AgentHistoryList.model_actions_filtered");
C["'Get all model actions from history as JSON'"];
D{"if: include is None ?"};
E["include = []"];
F["outputs = self.model_actions()"];
G["result = []"];
N("return: result");
subgraph "Begin: for o in outputs"
H[/"Begin: for o in outputs"\];
I[\"End: for o in outputs"/];
subgraph "Begin: for i in include"
J[/"Begin: for i in include"\];
K[\"End: for i in include"/];
L{"if: i == list(o.keys())[0] ?"};
M["result.append(o)"];
end
end
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| F;
F --> G;
I --> N;
N --> B;
G --> H;
K --> I;
H --> J;
J --> L;
L -->|"T"| M;
M --> K;
L -->|"F"| K;
```

## `AgentHistoryList.number_of_steps`

```mermaid
flowchart TD;
A("Begin: AgentHistoryList.number_of_steps");
B("End: AgentHistoryList.number_of_steps");
C["'Get the number of steps in the history'"];
D("return: len(self.history)");
A --> C;
C --> D;
D --> B;
```

## `AgentError.format_error`

```mermaid
flowchart TD;
A("Begin: AgentError.format_error");
B("End: AgentError.format_error");
C["'Format error message based on error type and optionally include trace'"];
D["message = ''"];
E{"if: isinstance(error, ValidationError) ?"};
F("return: f'{AgentError.VALIDATION_ERROR}\nDetails: {str(error)}'");
G{"if: isinstance(error, RateLimitError) ?"};
H("return: AgentError.RATE_LIMIT_ERROR");
I{"if: include_trace ?"};
J("return: f'{str(error)}\nStacktrace:\n{traceback.format_exc()}'");
K("return: f'{str(error)}'");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
G -->|"F"| I;
I -->|"T"| J;
I -->|"F"| K;
K --> B;
```

## `sample_browser_state`

```mermaid
flowchart TD;
A("Begin: sample_browser_state");
B("End: sample_browser_state");
C("return: BrowserState(url='https://example.com', title='Example Page', tabs=[TabInfo(url='https://example.com', title='Example Page', page_id=1)], screenshot='screenshot1.png', element_tree=DOMElementNode(tag_name='root', is_visible=True, parent=None, xpath='', attributes={}, children=[]), selector_map={})");
A --> C;
C --> B;
```

## `action_registry`

```mermaid
flowchart TD;
A("Begin: action_registry");
B("End: action_registry");
C["registry = Registry()"];
D("return: registry.create_action_model()");
A --> C;
C --> D;
D --> B;
```

## `action_registry.click_element`

```mermaid
flowchart TD;
A("Begin: action_registry.click_element");
B("End: action_registry.click_element");
A --> B;
```

## `action_registry.extract_page_content`

```mermaid
flowchart TD;
A("Begin: action_registry.extract_page_content");
B("End: action_registry.extract_page_content");
A --> B;
```

## `action_registry.done`

```mermaid
flowchart TD;
A("Begin: action_registry.done");
B("End: action_registry.done");
A --> B;
```

## `sample_history`

```mermaid
flowchart TD;
A("Begin: sample_history");
B("End: sample_history");
C["click_action = action_registry(click_element={'index': 1})"];
D["extract_action = action_registry(extract_page_content={'value': 'text'})"];
E["done_action = action_registry(done={'text': 'Task completed'})"];
F["histories = [AgentHistory(model_output=AgentOutput(current_state=AgentBrain(evaluation_previous_goal='None', memory='Started task', next_goal='Click button'), action=[click_action]), result=[ActionResult(is_done=False)], state=BrowserStateHistory(url='https://example.com', title='Page 1', tabs=[TabInfo(url='https://example.com', title='Page 1', page_id=1)], screenshot='screenshot1.png', interacted_element=[{'xpath': '//button[1]'}])), AgentHistory(model_output=AgentOutput(current_state=AgentBrain(evaluation_previous_goal='Clicked button', memory='Button clicked', next_goal='Extract content'), action=[extract_action]), result=[ActionResult(is_done=False, extracted_content='Extracted text', error='Failed to extract completely')], state=BrowserStateHistory(url='https://example.com/page2', title='Page 2', tabs=[TabInfo(url='https://example.com/page2', title='Page 2', page_id=2)], screenshot='screenshot2.png', interacted_element=[{'xpath': '//div[1]'}])), AgentHistory(model_output=AgentOutput(current_state=AgentBrain(evaluation_previous_goal='Extracted content', memory='Content extracted', next_goal='Finish task'), action=[done_action]), result=[ActionResult(is_done=True, extracted_content='Task completed', error=None)], state=BrowserStateHistory(url='https://example.com/page2', title='Page 2', tabs=[TabInfo(url='https://example.com/page2', title='Page 2', page_id=2)], screenshot='screenshot3.png', interacted_element=[{'xpath': '//div[1]'}]))]"];
G("return: AgentHistoryList(history=histories)");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `test_last_model_output`

```mermaid
flowchart TD;
A("Begin: test_last_model_output");
B("End: test_last_model_output");
C["last_output = sample_history.last_action()"];
D["print(last_output)"];
A --> C;
C --> D;
D --> B;
```

## `test_get_errors`

```mermaid
flowchart TD;
A("Begin: test_get_errors");
B("End: test_get_errors");
C["errors = sample_history.errors()"];
A --> C;
C --> B;
```

## `test_final_result`

```mermaid
flowchart TD;
A("Begin: test_final_result");
B("End: test_final_result");
A --> B;
```

## `test_is_done`

```mermaid
flowchart TD;
A("Begin: test_is_done");
B("End: test_is_done");
A --> B;
```

## `test_urls`

```mermaid
flowchart TD;
A("Begin: test_urls");
B("End: test_urls");
C["urls = sample_history.urls()"];
A --> C;
C --> B;
```

## `test_all_screenshots`

```mermaid
flowchart TD;
A("Begin: test_all_screenshots");
B("End: test_all_screenshots");
C["screenshots = sample_history.screenshots()"];
A --> C;
C --> B;
```

## `test_all_model_outputs`

```mermaid
flowchart TD;
A("Begin: test_all_model_outputs");
B("End: test_all_model_outputs");
C["outputs = sample_history.model_actions()"];
D["print(f'DEBUG: {outputs[0]}')"];
A --> C;
C --> D;
D --> B;
```

## `test_all_model_outputs_filtered`

```mermaid
flowchart TD;
A("Begin: test_all_model_outputs_filtered");
B("End: test_all_model_outputs_filtered");
C["filtered = sample_history.model_actions_filtered(include=['click_element'])"];
A --> C;
C --> B;
```

## `test_empty_history`

```mermaid
flowchart TD;
A("Begin: test_empty_history");
B("End: test_empty_history");
C["empty_history = AgentHistoryList(history=[])"];
A --> C;
C --> B;
```

## `test_action_creation`

```mermaid
flowchart TD;
A("Begin: test_action_creation");
B("End: test_action_creation");
C["click_action = action_registry(click_element={'index': 1})"];
A --> C;
C --> B;
```

## `ManagedMessage.to_json`

```mermaid
flowchart TD;
A("Begin: ManagedMessage.to_json");
B("End: ManagedMessage.to_json");
C["\n\t\tReturns the JSON representation of the model.\n\n\t\tIt uses langchain's `dumps` function to serialize the `message`\n\t\tproperty before encoding the overall dict with json.dumps.\n\t\t"];
D["data = original_dump(self)"];
E["data['message'] = dumpd(self.message)"];
F("return: data");
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `ManagedMessage.validate`

```mermaid
flowchart TD;
A("Begin: ManagedMessage.validate");
B("End: ManagedMessage.validate");
C["\n\t\tCustom validator that uses langchain's `loads` function\n\t\tto parse the message if it is provided as a JSON string.\n\t\t"];
D{"if: isinstance(value, dict) and 'message' in value ?"};
E["value['message'] = load(value['message'])"];
F("return: value");
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| F;
F --> B;
```

## `MessageHistory.add_message`

```mermaid
flowchart TD;
A("Begin: MessageHistory.add_message");
B("End: MessageHistory.add_message");
C["'Add message with metadata to history'"];
D{"if: position is None ?"};
E["self.messages.append(ManagedMessage(message=message, metadata=metadata))"];
F["self.messages.insert(position, ManagedMessage(message=message, metadata=metadata))"];
G["self.current_tokens += metadata.tokens"];
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
E --> G;
F --> G;
G --> B;
```

## `MessageHistory.add_model_output`

```mermaid
flowchart TD;
A("Begin: MessageHistory.add_model_output");
B("End: MessageHistory.add_model_output");
C["'Add model output as AI message'"];
D["tool_calls = [{'name': 'AgentOutput', 'args': output.model_dump(mode='json', exclude_unset=True), 'id': '1', 'type': 'tool_call'}]"];
E["msg = AIMessage(content='', tool_calls=tool_calls)"];
F["self.add_message(msg, MessageMetadata(tokens=100))"];
G["tool_message = ToolMessage(content='', tool_call_id='1')"];
H["self.add_message(tool_message, MessageMetadata(tokens=10))"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> H;
H --> B;
```

## `MessageHistory.get_messages`

```mermaid
flowchart TD;
A("Begin: MessageHistory.get_messages");
B("End: MessageHistory.get_messages");
C["'Get all messages'"];
D("return: [m.message for m in self.messages]");
A --> C;
C --> D;
D --> B;
```

## `MessageHistory.get_total_tokens`

```mermaid
flowchart TD;
A("Begin: MessageHistory.get_total_tokens");
B("End: MessageHistory.get_total_tokens");
C["'Get total tokens in history'"];
D("return: self.current_tokens");
A --> C;
C --> D;
D --> B;
```

## `MessageHistory.remove_oldest_message`

```mermaid
flowchart TD;
A("Begin: MessageHistory.remove_oldest_message");
B("End: MessageHistory.remove_oldest_message");
C["'Remove oldest non-system message'"];
subgraph "Begin: for (i, msg) in enumerate(self.messages)"
D[/"Begin: for (i, msg) in enumerate(self.messages)"\];
E[\"End: for (i, msg) in enumerate(self.messages)"/];
F{"if: not isinstance(msg.message, SystemMessage) ?"};
G["self.current_tokens -= msg.metadata.tokens"];
H["self.messages.pop(i)"];
I["break"];
end
A --> C;
E --> B;
C --> D;
D --> F;
F -->|"T"| G;
G --> H;
H --> I;
I --> E;
F -->|"F"| E;
```

## `MessageHistory.remove_last_state_message`

```mermaid
flowchart TD;
A("Begin: MessageHistory.remove_last_state_message");
B("End: MessageHistory.remove_last_state_message");
C["'Remove last state message from history'"];
D{"if: len(self.messages) > 2 and isinstance(self.messages[-1].message, HumanMessage) ?"};
E["self.current_tokens -= self.messages[-1].metadata.tokens"];
F["self.messages.pop()"];
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
F --> B;
D -->|"F"| B;
```

## `message_manager`

```mermaid
flowchart TD;
A("Begin: message_manager");
B("End: message_manager");
C["task = 'Test task'"];
D["action_descriptions = 'Test actions'"];
E("return: MessageManager(task=task, system_message=SystemMessage(content=action_descriptions), settings=MessageManagerSettings(max_input_tokens=1000, estimated_characters_per_token=3, image_tokens=800))");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `test_initial_messages`

```mermaid
flowchart TD;
A("Begin: test_initial_messages");
B("End: test_initial_messages");
C["'Test that message manager initializes with system and task messages'"];
D["messages = message_manager.get_messages()"];
A --> C;
C --> D;
D --> B;
```

## `test_add_state_message`

```mermaid
flowchart TD;
A("Begin: test_add_state_message");
B("End: test_add_state_message");
C["'Test adding browser state message'"];
D["state = BrowserState(url='https://test.com', title='Test Page', element_tree=DOMElementNode(tag_name='div', attributes={}, children=[], is_visible=True, parent=None, xpath='//div'), selector_map={}, tabs=[TabInfo(page_id=1, url='https://test.com', title='Test Page')])"];
E["message_manager.add_state_message(state)"];
F["messages = message_manager.get_messages()"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `test_add_state_with_memory_result`

```mermaid
flowchart TD;
A("Begin: test_add_state_with_memory_result");
B("End: test_add_state_with_memory_result");
C["'Test adding state with result that should be included in memory'"];
D["state = BrowserState(url='https://test.com', title='Test Page', element_tree=DOMElementNode(tag_name='div', attributes={}, children=[], is_visible=True, parent=None, xpath='//div'), selector_map={}, tabs=[TabInfo(page_id=1, url='https://test.com', title='Test Page')])"];
E["result = ActionResult(extracted_content='Important content', include_in_memory=True)"];
F["message_manager.add_state_message(state, [result])"];
G["messages = message_manager.get_messages()"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `test_add_state_with_non_memory_result`

```mermaid
flowchart TD;
A("Begin: test_add_state_with_non_memory_result");
B("End: test_add_state_with_non_memory_result");
C["'Test adding state with result that should not be included in memory'"];
D["state = BrowserState(url='https://test.com', title='Test Page', element_tree=DOMElementNode(tag_name='div', attributes={}, children=[], is_visible=True, parent=None, xpath='//div'), selector_map={}, tabs=[TabInfo(page_id=1, url='https://test.com', title='Test Page')])"];
E["result = ActionResult(extracted_content='Temporary content', include_in_memory=False)"];
F["message_manager.add_state_message(state, [result])"];
G["messages = message_manager.get_messages()"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `test_token_overflow_handling_with_real_flow`

```mermaid
flowchart TD;
A("Begin: test_token_overflow_handling_with_real_flow");
B("End: test_token_overflow_handling_with_real_flow");
C["'Test handling of token overflow in a realistic message flow'"];
D["message_manager.settings.max_input_tokens = max_tokens"];
subgraph "Begin: for i in range(200)"
E[/"Begin: for i in range(200)"\];
F[\"End: for i in range(200)"/];
G["state = BrowserState(url=f'https://test{i}.com', title=f'Test Page {i}', element_tree=DOMElementNode(tag_name='div', attributes={}, children=[DOMTextNode(text=f'Content {j} ' * (10 + i), is_visible=True, parent=None) for j in range(5)], is_visible=True, parent=None, xpath='//div'), selector_map={j: f'//div[{j}]' for j in range(5)}, tabs=[TabInfo(page_id=1, url=f'https://test{i}.com', title=f'Test Page {i}')])"];
H["result = None"];
I{"if: i % 2 == 0 ?"};
J["result = ActionResult(extracted_content=f'Important content from step {i}' * 5, include_in_memory=i % 4 == 0)"];
K{"if: result ?"};
L["message_manager.add_state_message(state, [result])"];
M["message_manager.add_state_message(state)"];
Q{"except ValueError as e ?"};
R{"if: 'Max token limit reached - history is too long' in str(e) ?"};
S("return: ");
T("raise e");
U["last_msg = messages[-1]"];
V{"if: i % 4 == 0 ?"};
W{"if: i % 2 == 0 and not i % 4 == 0 ?"};
X{"if: isinstance(last_msg.content, list) ?"};
Y["output = AgentOutput(current_state=AgentBrain(evaluation_previous_goal=f'Success in step {i}', memory=f'Memory from step {i}', next_goal=f'Goal for step {i + 1}'), action=[ActionModel()])"];
Z["message_manager._remove_last_state_message()"];
AA["message_manager.add_model_output(output)"];
AB["messages = [m.message for m in message_manager.state.history.messages]"];
AC["token_usage = message_manager.state.history.current_tokens"];
AD["token_limit = message_manager.settings.max_input_tokens"];
AE["total_tokens = 0"];
AF["real_tokens = []"];
AG["stored_tokens = []"];
subgraph "Begin: try"
N[/"Begin: try"\];
O[\"End: try"/];
P["messages = message_manager.get_messages()"];
end
subgraph "Begin: for msg in message_manager.state.history.messages"
AH[/"Begin: for msg in message_manager.state.history.messages"\];
AI[\"End: for msg in message_manager.state.history.messages"/];
AJ["total_tokens += msg.metadata.tokens"];
AK["stored_tokens.append(msg.metadata.tokens)"];
AL["real_tokens.append(message_manager._count_tokens(msg.message))"];
end
end
A --> C;
C --> D;
F --> B;
D --> E;
E --> G;
G --> H;
H --> I;
I -->|"T"| J;
J --> K;
I -->|"F"| K;
K -->|"T"| L;
K -->|"F"| M;
O --> Q;
Q -->|"T"| R;
R -->|"T"| S;
R -->|"F"| T;
Q -->|"F"| U;
U --> V;
V -->|"T"| W;
V -->|"F"| W;
W -->|"T"| X;
X -->|"T"| Y;
X -->|"F"| Y;
W -->|"F"| Y;
Y --> Z;
Z --> AA;
AA --> AB;
AB --> AC;
AC --> AD;
AD --> AE;
AE --> AF;
AF --> AG;
AI --> F;
L --> N;
M --> N;
N --> P;
P --> O;
AG --> AH;
AH --> AJ;
AJ --> AK;
AK --> AL;
AL --> AI;
```

## `extract_json_from_model_output`

```mermaid
flowchart TD;
A("Begin: extract_json_from_model_output");
B("End: extract_json_from_model_output");
C["'Extract JSON from model output, handling both plain JSON and code-block-wrapped JSON.'"];
K{"except json.JSONDecodeError as e ?"};
L["logger.warning(f'Failed to parse model output: {content} {str(e)}')"];
M("raise ValueError('Could not parse response.')");
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F{"if: '```' in content ?"};
G["content = content.split('```')[1]"];
H{"if: '\n' in content ?"};
I["content = content.split('\n', 1)[1]"];
J("return: json.loads(content)");
end
A --> C;
E --> K;
K -->|"T"| L;
L --> M;
M --> B;
K -->|"F"| B;
C --> D;
D --> F;
F -->|"T"| G;
G --> H;
H -->|"T"| I;
I --> J;
H -->|"F"| J;
F -->|"F"| J;
J --> E;
```

## `convert_input_messages`

```mermaid
flowchart TD;
A("Begin: convert_input_messages");
B("End: convert_input_messages");
C["'Convert input messages to a format that is compatible with the planner model'"];
D{"if: model_name is None ?"};
E("return: input_messages");
F{"if: model_name == 'deepseek-reasoner' or model_name.startswith('deepseek-r1') ?"};
G["converted_input_messages = _convert_messages_for_non_function_calling_models(input_messages)"];
H["merged_input_messages = _merge_successive_messages(converted_input_messages, HumanMessage)"];
I["merged_input_messages = _merge_successive_messages(merged_input_messages, AIMessage)"];
J("return: merged_input_messages");
K("return: input_messages");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
G --> H;
H --> I;
I --> J;
F -->|"F"| K;
K --> B;
```

## `_convert_messages_for_non_function_calling_models`

```mermaid
flowchart TD;
A("Begin: _convert_messages_for_non_function_calling_models");
B("End: _convert_messages_for_non_function_calling_models");
C["'Convert messages for non-function-calling models'"];
D["output_messages = []"];
S("return: output_messages");
subgraph "Begin: for message in input_messages"
E[/"Begin: for message in input_messages"\];
F[\"End: for message in input_messages"/];
G{"if: isinstance(message, HumanMessage) ?"};
H["output_messages.append(message)"];
I{"if: isinstance(message, SystemMessage) ?"};
J["output_messages.append(message)"];
K{"if: isinstance(message, ToolMessage) ?"};
L["output_messages.append(HumanMessage(content=message.content))"];
M{"if: isinstance(message, AIMessage) ?"};
N{"if: message.tool_calls ?"};
O["tool_calls = json.dumps(message.tool_calls)"];
P["output_messages.append(AIMessage(content=tool_calls))"];
Q["output_messages.append(message)"];
R("raise ValueError(f'Unknown message type: {type(message)}')");
end
A --> C;
C --> D;
F --> S;
S --> B;
D --> E;
E --> G;
G -->|"T"| H;
G -->|"F"| I;
I -->|"T"| J;
I -->|"F"| K;
K -->|"T"| L;
K -->|"F"| M;
M -->|"T"| N;
N -->|"T"| O;
O --> P;
N -->|"F"| Q;
M -->|"F"| R;
H --> F;
J --> F;
L --> F;
P --> F;
Q --> F;
R --> F;
```

## `_merge_successive_messages`

```mermaid
flowchart TD;
A("Begin: _merge_successive_messages");
B("End: _merge_successive_messages");
C["'Some models like deepseek-reasoner dont allow multiple human messages in a row. This function merges them into one.'"];
D["merged_messages = []"];
E["streak = 0"];
Q("return: merged_messages");
subgraph "Begin: for message in messages"
F[/"Begin: for message in messages"\];
G[\"End: for message in messages"/];
H{"if: isinstance(message, class_to_merge) ?"};
I["streak += 1"];
J{"if: streak > 1 ?"};
K{"if: isinstance(message.content, list) ?"};
L["merged_messages[-1].content += message.content[0]['text']"];
M["merged_messages[-1].content += message.content"];
N["merged_messages.append(message)"];
O["merged_messages.append(message)"];
P["streak = 0"];
end
A --> C;
C --> D;
D --> E;
G --> Q;
Q --> B;
E --> F;
F --> H;
H -->|"T"| I;
I --> J;
J -->|"T"| K;
K -->|"T"| L;
K -->|"F"| M;
J -->|"F"| N;
H -->|"F"| O;
O --> P;
L --> G;
M --> G;
N --> G;
P --> G;
```

## `save_conversation`

```mermaid
flowchart TD;
A("Begin: save_conversation");
B("End: save_conversation");
C["'Save conversation history to file.'"];
D["os.makedirs(os.path.dirname(target), exist_ok=True)"];
subgraph "Begin: with open(target, 'w', encoding=encoding)"
E[/"Begin: with open(target, 'w', encoding=encoding)"\];
F[\"End: with open(target, 'w', encoding=encoding)"/];
G["_write_messages_to_file(f, input_messages)"];
H["_write_response_to_file(f, response)"];
end
A --> C;
C --> D;
F --> B;
D --> E;
E --> G;
G --> H;
H --> F;
```

## `_write_messages_to_file`

```mermaid
flowchart TD;
A("Begin: _write_messages_to_file");
B("End: _write_messages_to_file");
C["'Write messages to conversation file'"];
subgraph "Begin: for message in messages"
D[/"Begin: for message in messages"\];
E[\"End: for message in messages"/];
F["f.write(f' {message.__class__.__name__} \n')"];
G{"if: isinstance(message.content, list) ?"};
L{"if: isinstance(message.content, str) ?"};
Q{"except json.JSONDecodeError ?"};
R["f.write(message.content.strip() + '\n')"];
S["f.write('\n')"];
subgraph "Begin: for item in message.content"
H[/"Begin: for item in message.content"\];
I[\"End: for item in message.content"/];
J{"if: isinstance(item, dict) and item.get('type') == 'text' ?"};
K["f.write(item['text'].strip() + '\n')"];
end
subgraph "Begin: try"
M[/"Begin: try"\];
N[\"End: try"/];
O["content = json.loads(message.content)"];
P["f.write(json.dumps(content, indent=2) + '\n')"];
end
end
A --> C;
E --> B;
C --> D;
D --> F;
F --> G;
G -->|"F"| L;
N --> Q;
Q -->|"T"| R;
I --> S;
R --> S;
Q -->|"F"| S;
L -->|"F"| S;
S --> E;
G -->|"T"| H;
H --> J;
J -->|"T"| K;
K --> I;
J -->|"F"| I;
L -->|"T"| M;
M --> O;
O --> P;
P --> N;
```

## `_write_response_to_file`

```mermaid
flowchart TD;
A("Begin: _write_response_to_file");
B("End: _write_response_to_file");
C["'Write model response to conversation file'"];
D["f.write(' RESPONSE\n')"];
E["f.write(json.dumps(json.loads(response.model_dump_json(exclude_unset=True)), indent=2))"];
A --> C;
C --> D;
D --> E;
E --> B;
```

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
H["task_message = HumanMessage(content=f'Your ultimate task is: """{self.task}""". If you achieved your ultimate task, stop everything and use the done action in the next step to complete the task. If not, continue as usual.')"];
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
C["content = f'Your new ultimate task is: """{new_task}""". Take the previous context into account and finish your new ultimate task. '"];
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
C["'\n\t\tGet the system prompt for the agent.\n\n\t\tReturns:\n\t\t    SystemMessage: Formatted system prompt\n\t\t'"];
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
C("return: SystemMessage(content='You are a planning agent that helps break down tasks into smaller steps and reason about the current state.\nYour role is to:\n1. Analyze the current state and history\n2. Evaluate progress towards the ultimate goal\n3. Identify potential challenges or roadblocks\n4. Suggest the next high-level steps to take\n\nInside your messages, there will be AI messages from different agents with different formats.\n\nYour output format should be always a JSON object with the following fields:\n{\n    "state_analysis": "Brief analysis of the current state and what has been done so far",\n    "progress_evaluation": "Evaluation of progress towards the ultimate goal (as percentage and description)",\n    "challenges": "List any potential challenges or roadblocks",\n    "next_steps": "List 2-3 concrete next steps to take",\n    "reasoning": "Explain your reasoning for the suggested next steps"\n}\n\nIgnore the other AI messages output structures.\n\nKeep your responses concise and focused on actionable insights.')");
A --> C;
C --> B;
```

## `log_response`

```mermaid
flowchart TD;
A("Begin: log_response");
B("End: log_response");
C["Utility function to log the model's response."];
D{"if: 'Success' in response.current_state.evaluation_previous_goal ?"};
E["emoji = '👍'"];
F{"if: 'Failed' in response.current_state.evaluation_previous_goal ?"};
G["emoji = '⚠'"];
H["emoji = '🤷'"];
I["logger.info(f'{emoji} Eval: {response.current_state.evaluation_previous_goal}')"];
J["logger.info(f'🧠 Memory: {response.current_state.memory}')"];
K["logger.info(f'🎯 Next goal: {response.current_state.next_goal}')"];
subgraph "Begin: for (i, action) in enumerate(response.action)"
L[/"Begin: for (i, action) in enumerate(response.action)"\];
M[\"End: for (i, action) in enumerate(response.action)"/];
N["logger.info(f'🛠️  Action {i + 1}/{len(response.action)}: {action.model_dump_json(exclude_unset=True)}')"];
end
A --> C;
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
D["logger.info(f'🚀 Starting task: {self.task}')"];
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
D["logger.info('🔄 pausing Agent ')"];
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
D["logger.info('▶️ Agent resuming')"];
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
D["logger.info('⏹️ Agent stopping')"];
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

## `RegisteredAction.prompt_description`

```mermaid
flowchart TD;
A("Begin: RegisteredAction.prompt_description");
B("End: RegisteredAction.prompt_description");
C["'Get a description of the action for the prompt'"];
D["skip_keys = ['title']"];
E["s = f'{self.description}: \n'"];
F["s += '{' + str(self.name) + ': '"];
G["s += str({k: {sub_k: sub_v for sub_k, sub_v in v.items() if sub_k not in skip_keys} for k, v in self.param_model.schema()['properties'].items()})"];
H["s += '}'"];
I("return: s");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> H;
H --> I;
I --> B;
```

## `ActionModel.get_index`

```mermaid
flowchart TD;
A("Begin: ActionModel.get_index");
B("End: ActionModel.get_index");
C["'Get the index of the action'"];
D["params = self.model_dump(exclude_unset=True).values()"];
E{"if: not params ?"};
F("return: None");
K("return: None");
subgraph "Begin: for param in params"
G[/"Begin: for param in params"\];
H[\"End: for param in params"/];
I{"if: param is not None and 'index' in param ?"};
J("return: param['index']");
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
H --> K;
K --> B;
E -->|"F"| G;
G --> I;
I -->|"T"| J;
J --> H;
I -->|"F"| H;
```

## `ActionModel.set_index`

```mermaid
flowchart TD;
A("Begin: ActionModel.set_index");
B("End: ActionModel.set_index");
C["'Overwrite the index of the action'"];
D["action_data = self.model_dump(exclude_unset=True)"];
E["action_name = next(iter(action_data.keys()))"];
F["action_params = getattr(self, action_name)"];
G{"if: hasattr(action_params, 'index') ?"};
H["action_params.index = index"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G -->|"T"| H;
H --> B;
G -->|"F"| B;
```

## `ActionRegistry.get_prompt_description`

```mermaid
flowchart TD;
A("Begin: ActionRegistry.get_prompt_description");
B("End: ActionRegistry.get_prompt_description");
C["'Get a description of all actions for the prompt'"];
D("return: '\n'.join([action.prompt_description() for action in self.actions.values()])");
A --> C;
C --> D;
D --> B;
```

## `Registry.__init__`

```mermaid
flowchart TD;
A("Begin: Registry.__init__");
B("End: Registry.__init__");
C["self.registry = ActionRegistry()"];
D["self.telemetry = ProductTelemetry()"];
E["self.exclude_actions = exclude_actions if exclude_actions is not None else []"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `Registry._create_param_model`

```mermaid
flowchart TD;
A("Begin: Registry._create_param_model");
B("End: Registry._create_param_model");
C["'Creates a Pydantic model from function signature'"];
D["sig = signature(function)"];
E["params = {name: (param.annotation, ... if param.default == param.empty else param.default) for name, param in sig.parameters.items() if name != 'browser' and name != 'page_extraction_llm' and name != 'available_file_paths'}"];
F("return: create_model(f'{function.__name__}_parameters', __base__=ActionModel, **params)");
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `Registry.action`

```mermaid
flowchart TD;
A("Begin: Registry.action");
B("End: Registry.action");
C["'Decorator for registering actions'"];
D{"if: func.__name__ in self.exclude_actions ?"};
E("return: func");
F["actual_param_model = param_model or self._create_param_model(func)"];
G{"if: not iscoroutinefunction(func) ?"};
H("return: await asyncio.to_thread(func, *args, **kwargs)");
I["async_wrapper.__signature__ = signature(func)"];
J["async_wrapper.__name__ = func.__name__"];
K["async_wrapper.__annotations__ = func.__annotations__"];
L["wrapped_func = async_wrapper"];
M["wrapped_func = func"];
N["action = RegisteredAction(name=func.__name__, description=description, function=wrapped_func, param_model=actual_param_model)"];
O["self.registry.actions[func.__name__] = action"];
P("return: func");
Q("return: decorator");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F --> G;
G -->|"T"| H;
I --> J;
J --> K;
K --> L;
G -->|"F"| M;
L --> N;
M --> N;
N --> O;
O --> P;
Q --> B;
```

## `Registry.action.decorator`

```mermaid
flowchart TD;
A("Begin: Registry.action.decorator");
B("End: Registry.action.decorator");
C{"if: func.__name__ in self.exclude_actions ?"};
D("return: func");
E["actual_param_model = param_model or self._create_param_model(func)"];
F{"if: not iscoroutinefunction(func) ?"};
G("return: await asyncio.to_thread(func, *args, **kwargs)");
H["async_wrapper.__signature__ = signature(func)"];
I["async_wrapper.__name__ = func.__name__"];
J["async_wrapper.__annotations__ = func.__annotations__"];
K["wrapped_func = async_wrapper"];
L["wrapped_func = func"];
M["action = RegisteredAction(name=func.__name__, description=description, function=wrapped_func, param_model=actual_param_model)"];
N["self.registry.actions[func.__name__] = action"];
O("return: func");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> F;
F -->|"T"| G;
H --> I;
I --> J;
J --> K;
F -->|"F"| L;
K --> M;
L --> M;
M --> N;
N --> O;
O --> B;
```

## `Registry._replace_sensitive_data`

```mermaid
flowchart TD;
A("Begin: Registry._replace_sensitive_data");
B("End: Registry._replace_sensitive_data");
C["'Replaces the sensitive data in the params'"];
D["secret_pattern = re.compile('<secret>(.*?)</secret>')"];
E{"if: isinstance(value, str) ?"};
F["matches = secret_pattern.findall(value)"];
K("return: value");
L{"if: isinstance(value, dict) ?"};
M("return: {k: replace_secrets(v) for k, v in value.items()}");
N{"if: isinstance(value, list) ?"};
O("return: [replace_secrets(v) for v in value]");
P("return: value");
T("return: params");
subgraph "Begin: for placeholder in matches"
G[/"Begin: for placeholder in matches"\];
H[\"End: for placeholder in matches"/];
I{"if: placeholder in sensitive_data ?"};
J["value = value.replace(f'<secret>{placeholder}</secret>', sensitive_data[placeholder])"];
end
subgraph "Begin: for (key, value) in params.model_dump().items()"
Q[/"Begin: for (key, value) in params.model_dump().items()"\];
R[\"End: for (key, value) in params.model_dump().items()"/];
S["params.__dict__[key] = replace_secrets(value)"];
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
H --> K;
E -->|"F"| L;
L -->|"T"| M;
L -->|"F"| N;
N -->|"T"| O;
N -->|"F"| P;
R --> T;
T --> B;
F --> G;
G --> I;
I -->|"T"| J;
J --> H;
I -->|"F"| H;
Q --> S;
S --> R;
```

## `Registry._replace_sensitive_data.replace_secrets`

```mermaid
flowchart TD;
A("Begin: Registry._replace_sensitive_data.replace_secrets");
B("End: Registry._replace_sensitive_data.replace_secrets");
C{"if: isinstance(value, str) ?"};
D["matches = secret_pattern.findall(value)"];
I("return: value");
J{"if: isinstance(value, dict) ?"};
K("return: {k: replace_secrets(v) for k, v in value.items()}");
L{"if: isinstance(value, list) ?"};
M("return: [replace_secrets(v) for v in value]");
N("return: value");
subgraph "Begin: for placeholder in matches"
E[/"Begin: for placeholder in matches"\];
F[\"End: for placeholder in matches"/];
G{"if: placeholder in sensitive_data ?"};
H["value = value.replace(f'<secret>{placeholder}</secret>', sensitive_data[placeholder])"];
end
A --> C;
C -->|"T"| D;
F --> I;
C -->|"F"| J;
J -->|"T"| K;
J -->|"F"| L;
L -->|"T"| M;
L -->|"F"| N;
N --> B;
D --> E;
E --> G;
G -->|"T"| H;
H --> F;
G -->|"F"| F;
```

## `Registry.create_action_model`

```mermaid
flowchart TD;
A("Begin: Registry.create_action_model");
B("End: Registry.create_action_model");
C["'Creates a Pydantic model from registered actions'"];
D["fields = {name: (Optional[action.param_model], Field(default=None, description=action.description)) for name, action in self.registry.actions.items() if include_actions is None or name in include_actions}"];
E["self.telemetry.capture(ControllerRegisteredFunctionsTelemetryEvent(registered_functions=[RegisteredFunction(name=name, params=action.param_model.model_json_schema()) for name, action in self.registry.actions.items() if include_actions is None or name in include_actions]))"];
F("return: create_model('ActionModel', __base__=ActionModel, **fields)");
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `Registry.get_prompt_description`

```mermaid
flowchart TD;
A("Begin: Registry.get_prompt_description");
B("End: Registry.get_prompt_description");
C["'Get a description of all actions for the prompt'"];
D("return: self.registry.get_prompt_description()");
A --> C;
C --> D;
D --> B;
```

## `NoParamsAction.ignore_all_inputs`

```mermaid
flowchart TD;
A("Begin: NoParamsAction.ignore_all_inputs");
B("End: NoParamsAction.ignore_all_inputs");
C("return: {}");
A --> C;
C --> B;
```

## `Controller.__init__`

```mermaid
flowchart TD;
A("Begin: Controller.__init__");
B("End: Controller.__init__");
C["self.registry = Registry[Context](exclude_actions)"];
D["'Register all default browser actions'"];
E{"if: output_model is not None ?"};
F["success: bool = True"];
G["output_dict = params.model_dump(exclude={'success'})"];
H("return: ActionResult(is_done=True, success=params.success, extracted_content=json.dumps(output_dict))");
I("return: ActionResult(is_done=True, success=params.success, extracted_content=params.text)");
J["page = await browser.get_current_page()"];
K["await page.goto(f'https://www.google.com/search?q={params.query}&udm=14')"];
L["await page.wait_for_load_state()"];
M["msg = f'🔍  Searched for "{params.query}" in Google'"];
N["logger.info(msg)"];
O("return: ActionResult(extracted_content=msg, include_in_memory=True)");
P["page = await browser.get_current_page()"];
Q["await page.goto(params.url)"];
R["await page.wait_for_load_state()"];
S["msg = f'🔗  Navigated to {params.url}'"];
T["logger.info(msg)"];
U("return: ActionResult(extracted_content=msg, include_in_memory=True)");
V["await browser.go_back()"];
W["msg = '🔙  Navigated back'"];
X["logger.info(msg)"];
Y("return: ActionResult(extracted_content=msg, include_in_memory=True)");
Z["msg = f'🕒  Waiting for {seconds} seconds'"];
AA["logger.info(msg)"];
AB["await asyncio.sleep(seconds)"];
AC("return: ActionResult(extracted_content=msg, include_in_memory=True)");
AD["session = await browser.get_session()"];
AE{"if: params.index not in await browser.get_selector_map() ?"};
AF("raise Exception(f'Element with index {params.index} does not exist - retry or use alternative actions')");
AG["element_node = await browser.get_dom_element_by_index(params.index)"];
AH["initial_pages = len(session.context.pages)"];
AI{"if: await browser.is_file_uploader(element_node) ?"};
AJ["msg = f'Index {params.index} - has an element which opens file upload dialog. To upload files please use a specific function to upload files '"];
AK["logger.info(msg)"];
AL("return: ActionResult(extracted_content=msg, include_in_memory=True)");
AM["msg = None"];
BB{"except Exception as e ?"};
BC["logger.warning(f'Element not clickable with index {params.index} - most likely the page changed')"];
BD("return: ActionResult(error=str(e))");
BE{"if: params.index not in await browser.get_selector_map() ?"};
BF("raise Exception(f'Element index {params.index} does not exist - retry or use alternative actions')");
BG["element_node = await browser.get_dom_element_by_index(params.index)"];
BH["await browser._input_text_element_node(element_node, params.text)"];
BI{"if: not has_sensitive_data ?"};
BJ["msg = f'⌨️  Input {params.text} into index {params.index}'"];
BK["msg = f'⌨️  Input sensitive data into index {params.index}'"];
BL["logger.info(msg)"];
BM["logger.debug(f'Element xpath: {element_node.xpath}')"];
BN("return: ActionResult(extracted_content=msg, include_in_memory=True)");
BO["await browser.switch_to_tab(params.page_id)"];
BP["page = await browser.get_current_page()"];
BQ["await page.wait_for_load_state()"];
BR["msg = f'🔄  Switched to tab {params.page_id}'"];
BS["logger.info(msg)"];
BT("return: ActionResult(extracted_content=msg, include_in_memory=True)");
BU["await browser.create_new_tab(params.url)"];
BV["msg = f'🔗  Opened new tab with {params.url}'"];
BW["logger.info(msg)"];
BX("return: ActionResult(extracted_content=msg, include_in_memory=True)");
BY["page = await browser.get_current_page()"];
BZ["content = markdownify.markdownify(await page.content())"];
CA["prompt = 'Your task is to extract the content of the page. You will be given a page and a goal and you should extract all relevant information around this goal from the page. If the goal is vague, summarize the page. Respond in json format. Extraction goal: {goal}, Page: {page}'"];
CB["template = PromptTemplate(input_variables=['goal', 'page'], template=prompt)"];
CI{"except Exception as e ?"};
CJ["logger.debug(f'Error extracting content: {e}')"];
CK["msg = f'📄  Extracted from page\n: {content}\n'"];
CL["logger.info(msg)"];
CM("return: ActionResult(extracted_content=msg)");
CN["page = await browser.get_current_page()"];
CO{"if: params.amount is not None ?"};
CP["await page.evaluate(f'window.scrollBy(0, {params.amount});')"];
CQ["await page.evaluate('window.scrollBy(0, window.innerHeight);')"];
CR["amount = f'{params.amount} pixels' if params.amount is not None else 'one page'"];
CS["msg = f'🔍  Scrolled down the page by {amount}'"];
CT["logger.info(msg)"];
CU("return: ActionResult(extracted_content=msg, include_in_memory=True)");
CV["page = await browser.get_current_page()"];
CW{"if: params.amount is not None ?"};
CX["await page.evaluate(f'window.scrollBy(0, -{params.amount});')"];
CY["await page.evaluate('window.scrollBy(0, -window.innerHeight);')"];
CZ["amount = f'{params.amount} pixels' if params.amount is not None else 'one page'"];
DA["msg = f'🔍  Scrolled up the page by {amount}'"];
DB["logger.info(msg)"];
DC("return: ActionResult(extracted_content=msg, include_in_memory=True)");
DD["page = await browser.get_current_page()"];
DH{"except Exception as e ?"};
DI{"if: 'Unknown key' in str(e) ?"};
DR("raise e");
DS["msg = f'⌨️  Sent keys: {params.keys}'"];
DT["logger.info(msg)"];
DU("return: ActionResult(extracted_content=msg, include_in_memory=True)");
DV["page = await browser.get_current_page()"];
EP{"except Exception as e ?"};
EQ["msg = f"Failed to scroll to text '{text}': {str(e)}""];
ER["logger.error(msg)"];
ES("return: ActionResult(error=msg, include_in_memory=True)");
ET["'Get all options from a native dropdown'"];
EU["page = await browser.get_current_page()"];
EV["selector_map = await browser.get_selector_map()"];
EW["dom_element = selector_map[index]"];
GA{"except Exception as e ?"};
GB["logger.error(f'Failed to get dropdown options: {str(e)}')"];
GC["msg = f'Error getting options: {str(e)}'"];
GD["logger.info(msg)"];
GE("return: ActionResult(extracted_content=msg, include_in_memory=True)");
GF["'Select dropdown option by the text of the option you want to select'"];
GG["page = await browser.get_current_page()"];
GH["selector_map = await browser.get_selector_map()"];
GI["dom_element = selector_map[index]"];
GJ{"if: dom_element.tag_name != 'select' ?"};
GK["logger.error(f'Element is not a select! Tag: {dom_element.tag_name}, Attributes: {dom_element.attributes}')"];
GL["msg = f'Cannot select option: Element with index {index} is a {dom_element.tag_name}, not a select'"];
GM("return: ActionResult(extracted_content=msg, include_in_memory=True)");
GN["logger.debug(fAttempting to select '{text}' using xpath: {dom_element.xpath})"];
GO["logger.debug(f'Element attributes: {dom_element.attributes}')"];
GP["logger.debug(f'Element tag: {dom_element.tag_name}')"];
GQ["xpath = '//' + dom_element.xpath"];
HS{"except Exception as e ?"};
HT["msg = f'Selection failed: {str(e)}'"];
HU["logger.error(msg)"];
HV("return: ActionResult(error=msg, include_in_memory=True)");
subgraph "Begin: try"
AN[/"Begin: try"\];
AO[\"End: try"/];
AP["download_path = await browser._click_element_node(element_node)"];
AQ{"if: download_path ?"};
AR["msg = f'💾  Downloaded file to {download_path}'"];
AS["msg = f'🖱️  Clicked button with index {params.index}: {element_node.get_all_text_till_next_clickable_element(max_depth=2)}'"];
AT["logger.info(msg)"];
AU["logger.debug(f'Element xpath: {element_node.xpath}')"];
AV{"if: len(session.context.pages) > initial_pages ?"};
AW["new_tab_msg = 'New tab opened - switching to it'"];
AX["msg += f' - {new_tab_msg}'"];
AY["logger.info(new_tab_msg)"];
AZ["await browser.switch_to_tab(-1)"];
BA("return: ActionResult(extracted_content=msg, include_in_memory=True)");
end
subgraph "Begin: try"
CC[/"Begin: try"\];
CD[\"End: try"/];
CE["output = page_extraction_llm.invoke(template.format(goal=goal, page=content))"];
CF["msg = f'📄  Extracted from page\n: {output.content}\n'"];
CG["logger.info(msg)"];
CH("return: ActionResult(extracted_content=msg, include_in_memory=True)");
end
subgraph "Begin: try"
DE[/"Begin: try"\];
DF[\"End: try"/];
DG["await page.keyboard.press(params.keys)"];
end
subgraph "Begin: for key in params.keys"
DJ[/"Begin: for key in params.keys"\];
DK[\"End: for key in params.keys"/];
DO{"except Exception as e ?"};
DP["logger.debug(f'Error sending key {key}: {str(e)}')"];
DQ("raise e");
subgraph "Begin: try"
DL[/"Begin: try"\];
DM[\"End: try"/];
DN["await page.keyboard.press(key)"];
end
end
subgraph "Begin: try"
DW[/"Begin: try"\];
DX[\"End: try"/];
DY["locators = [page.get_by_text(text, exact=False), page.locator(f'text={text}'), page.locator(f"//*[contains(text(), '{text}')]")]"];
EM["msg = f"Text '{text}' not found or not visible on page""];
EN["logger.info(msg)"];
EO("return: ActionResult(extracted_content=msg, include_in_memory=True)");
subgraph "Begin: for locator in locators"
DZ[/"Begin: for locator in locators"\];
EA[\"End: for locator in locators"/];
EJ{"except Exception as e ?"};
EK["logger.debug(f'Locator attempt failed: {str(e)}')"];
EL["continue"];
subgraph "Begin: try"
EB[/"Begin: try"\];
EC[\"End: try"/];
ED{"if: await locator.count() > 0 and await locator.first.is_visible() ?"};
EE["await locator.first.scroll_into_view_if_needed()"];
EF["await asyncio.sleep(0.5)"];
EG["msg = f'🔍  Scrolled to text: {text}'"];
EH["logger.info(msg)"];
EI("return: ActionResult(extracted_content=msg, include_in_memory=True)");
end
end
end
subgraph "Begin: try"
EX[/"Begin: try"\];
EY[\"End: try"/];
EZ["all_options = []"];
FA["frame_index = 0"];
FS{"if: all_options ?"};
FT["msg = '\n'.join(all_options)"];
FU["msg += '\nUse the exact text string in select_dropdown_option'"];
FV["logger.info(msg)"];
FW("return: ActionResult(extracted_content=msg, include_in_memory=True)");
FX["msg = 'No options found in any frame for dropdown'"];
FY["logger.info(msg)"];
FZ("return: ActionResult(extracted_content=msg, include_in_memory=True)");
subgraph "Begin: for frame in page.frames"
FB[/"Begin: for frame in page.frames"\];
FC[\"End: for frame in page.frames"/];
FP{"except Exception as frame_e ?"};
FQ["logger.debug(f'Frame {frame_index} evaluation failed: {str(frame_e)}')"];
FR["frame_index += 1"];
subgraph "Begin: try"
FD[/"Begin: try"\];
FE[\"End: try"/];
FF["options = await frame.evaluate('\n\t\t\t\t\t\t\t(xpath) => {\n\t\t\t\t\t\t\t\tconst select = document.evaluate(xpath, document, null,\n\t\t\t\t\t\t\t\t\tXPathResult.FIRST_ORDERED_NODE_TYPE, null).singleNodeValue;\n\t\t\t\t\t\t\t\tif (!select) return null;\n\n\t\t\t\t\t\t\t\treturn {\n\t\t\t\t\t\t\t\t\toptions: Array.from(select.options).map(opt => ({\n\t\t\t\t\t\t\t\t\t\ttext: opt.text, //do not trim, because we are doing exact match in select_dropdown_option\n\t\t\t\t\t\t\t\t\t\tvalue: opt.value,\n\t\t\t\t\t\t\t\t\t\tindex: opt.index\n\t\t\t\t\t\t\t\t\t})),\n\t\t\t\t\t\t\t\t\tid: select.id,\n\t\t\t\t\t\t\t\t\tname: select.name\n\t\t\t\t\t\t\t\t};\n\t\t\t\t\t\t\t}\n\t\t\t\t\t\t', dom_element.xpath)"];
FG{"if: options ?"};
FH["logger.debug(f'Found dropdown in frame {frame_index}')"];
FI["logger.debug(fDropdown ID: {options['id']}, Name: {options['name']})"];
FJ["formatted_options = []"];
FO["all_options.extend(formatted_options)"];
subgraph "Begin: for opt in options['options']"
FK[/"Begin: for opt in options['options']"\];
FL[\"End: for opt in options['options']"/];
FM["encoded_text = json.dumps(opt['text'])"];
FN["formatted_options.append(f{opt['index']}: text={encoded_text})"];
end
end
end
end
subgraph "Begin: try"
GR[/"Begin: try"\];
GS[\"End: try"/];
GT["frame_index = 0"];
HP["msg = f"Could not select option '{text}' in any frame""];
HQ["logger.info(msg)"];
HR("return: ActionResult(extracted_content=msg, include_in_memory=True)");
subgraph "Begin: for frame in page.frames"
GU[/"Begin: for frame in page.frames"\];
GV[\"End: for frame in page.frames"/];
HK{"except Exception as frame_e ?"};
HL["logger.error(f'Frame {frame_index} attempt failed: {str(frame_e)}')"];
HM["logger.error(f'Frame type: {type(frame)}')"];
HN["logger.error(f'Frame URL: {frame.url}')"];
HO["frame_index += 1"];
subgraph "Begin: try"
GW[/"Begin: try"\];
GX[\"End: try"/];
GY["logger.debug(f'Trying frame {frame_index} URL: {frame.url}')"];
GZ["find_dropdown_js = "\n\t\t\t\t\t\t\t(xpath) => {\n\t\t\t\t\t\t\t\ttry {\n\t\t\t\t\t\t\t\t\tconst select = document.evaluate(xpath, document, null,\n\t\t\t\t\t\t\t\t\t\tXPathResult.FIRST_ORDERED_NODE_TYPE, null).singleNodeValue;\n\t\t\t\t\t\t\t\t\tif (!select) return null;\n\t\t\t\t\t\t\t\t\tif (select.tagName.toLowerCase() !== 'select') {\n\t\t\t\t\t\t\t\t\t\treturn {\n\t\t\t\t\t\t\t\t\t\t\terror: `Found element but it's a ${select.tagName}, not a SELECT`,\n\t\t\t\t\t\t\t\t\t\t\tfound: false\n\t\t\t\t\t\t\t\t\t\t};\n\t\t\t\t\t\t\t\t\t}\n\t\t\t\t\t\t\t\t\treturn {\n\t\t\t\t\t\t\t\t\t\tid: select.id,\n\t\t\t\t\t\t\t\t\t\tname: select.name,\n\t\t\t\t\t\t\t\t\t\tfound: true,\n\t\t\t\t\t\t\t\t\t\ttagName: select.tagName,\n\t\t\t\t\t\t\t\t\t\toptionCount: select.options.length,\n\t\t\t\t\t\t\t\t\t\tcurrentValue: select.value,\n\t\t\t\t\t\t\t\t\t\tavailableOptions: Array.from(select.options).map(o => o.text.trim())\n\t\t\t\t\t\t\t\t\t};\n\t\t\t\t\t\t\t\t} catch (e) {\n\t\t\t\t\t\t\t\t\treturn {error: e.toString(), found: false};\n\t\t\t\t\t\t\t\t}\n\t\t\t\t\t\t\t}\n\t\t\t\t\t\t""];
HA["dropdown_info = await frame.evaluate(find_dropdown_js, dom_element.xpath)"];
HB{"if: dropdown_info ?"};
HC{"if: not dropdown_info.get('found') ?"};
HD["logger.error(fFrame {frame_index} error: {dropdown_info.get('error')})"];
HE["continue"];
HF["logger.debug(f'Found dropdown in frame {frame_index}: {dropdown_info}')"];
HG["selected_option_values = await frame.locator('//' + dom_element.xpath).nth(0).select_option(label=text, timeout=1000)"];
HH["msg = f'selected option {text} with value {selected_option_values}'"];
HI["logger.info(msg + f' in frame {frame_index}')"];
HJ("return: ActionResult(extracted_content=msg, include_in_memory=True)");
end
end
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
G --> H;
E -->|"F"| I;
J --> K;
K --> L;
L --> M;
M --> N;
N --> O;
P --> Q;
Q --> R;
R --> S;
S --> T;
T --> U;
V --> W;
W --> X;
X --> Y;
Z --> AA;
AA --> AB;
AB --> AC;
AD --> AE;
AE -->|"T"| AF;
AE -->|"F"| AG;
AG --> AH;
AH --> AI;
AI -->|"T"| AJ;
AJ --> AK;
AK --> AL;
AI -->|"F"| AM;
AO --> BB;
BB -->|"T"| BC;
BC --> BD;
BB -->|"F"| BE;
BE -->|"T"| BF;
BE -->|"F"| BG;
BG --> BH;
BH --> BI;
BI -->|"T"| BJ;
BI -->|"F"| BK;
BJ --> BL;
BK --> BL;
BL --> BM;
BM --> BN;
BO --> BP;
BP --> BQ;
BQ --> BR;
BR --> BS;
BS --> BT;
BU --> BV;
BV --> BW;
BW --> BX;
BY --> BZ;
BZ --> CA;
CA --> CB;
CD --> CI;
CI -->|"T"| CJ;
CJ --> CK;
CK --> CL;
CL --> CM;
CI -->|"F"| CN;
CN --> CO;
CO -->|"T"| CP;
CO -->|"F"| CQ;
CP --> CR;
CQ --> CR;
CR --> CS;
CS --> CT;
CT --> CU;
CV --> CW;
CW -->|"T"| CX;
CW -->|"F"| CY;
CX --> CZ;
CY --> CZ;
CZ --> DA;
DA --> DB;
DB --> DC;
DF --> DH;
DH -->|"T"| DI;
DI -->|"F"| DR;
DK --> DS;
DH -->|"F"| DS;
DS --> DT;
DT --> DU;
DX --> EP;
EP -->|"T"| EQ;
EQ --> ER;
ER --> ES;
EP -->|"F"| ET;
ET --> EU;
EU --> EV;
EV --> EW;
EY --> GA;
GA -->|"T"| GB;
GB --> GC;
GC --> GD;
GD --> GE;
GA -->|"F"| GF;
GF --> GG;
GG --> GH;
GH --> GI;
GI --> GJ;
GJ -->|"T"| GK;
GK --> GL;
GL --> GM;
GJ -->|"F"| GN;
GN --> GO;
GO --> GP;
GP --> GQ;
GS --> HS;
HS -->|"T"| HT;
HT --> HU;
HU --> HV;
HV --> B;
HS -->|"F"| B;
AM --> AN;
AN --> AP;
AP --> AQ;
AQ -->|"T"| AR;
AQ -->|"F"| AS;
AR --> AT;
AS --> AT;
AT --> AU;
AU --> AV;
AV -->|"T"| AW;
AW --> AX;
AX --> AY;
AY --> AZ;
AZ --> BA;
AV -->|"F"| BA;
BA --> AO;
CB --> CC;
CC --> CE;
CE --> CF;
CF --> CG;
CG --> CH;
CH --> CD;
DD --> DE;
DE --> DG;
DG --> DF;
DI -->|"T"| DJ;
DM --> DO;
DO -->|"T"| DP;
DP --> DQ;
DQ --> DK;
DO -->|"F"| DK;
DJ --> DL;
DL --> DN;
DN --> DM;
DV --> DW;
DW --> DY;
EA --> EM;
EM --> EN;
EN --> EO;
EO --> DX;
DY --> DZ;
EC --> EJ;
EJ -->|"T"| EK;
EK --> EL;
EL --> DZ;
EL --> EA;
EJ -->|"F"| EA;
DZ --> EB;
EB --> ED;
ED -->|"T"| EE;
EE --> EF;
EF --> EG;
EG --> EH;
EH --> EI;
EI --> EC;
ED -->|"F"| EC;
EW --> EX;
EX --> EZ;
EZ --> FA;
FC --> FS;
FS -->|"T"| FT;
FT --> FU;
FU --> FV;
FV --> FW;
FS -->|"F"| FX;
FX --> FY;
FY --> FZ;
FW --> EY;
FZ --> EY;
FA --> FB;
FE --> FP;
FP -->|"T"| FQ;
FQ --> FR;
FP -->|"F"| FR;
FR --> FC;
FB --> FD;
FD --> FF;
FF --> FG;
FG -->|"T"| FH;
FH --> FI;
FI --> FJ;
FL --> FO;
FO --> FE;
FG -->|"F"| FE;
FJ --> FK;
FK --> FM;
FM --> FN;
FN --> FL;
GQ --> GR;
GR --> GT;
GV --> HP;
HP --> HQ;
HQ --> HR;
HR --> GS;
GT --> GU;
GX --> HK;
HK -->|"T"| HL;
HL --> HM;
HM --> HN;
HN --> HO;
HK -->|"F"| HO;
HO --> GV;
GU --> GW;
GW --> GY;
GY --> GZ;
GZ --> HA;
HA --> HB;
HB -->|"T"| HC;
HC -->|"T"| HD;
HD --> HE;
HE --> GW;
HC -->|"F"| HF;
HF --> HG;
HG --> HH;
HH --> HI;
HI --> HJ;
HJ --> GX;
HB -->|"F"| GX;
```

## `Controller.action`

```mermaid
flowchart TD;
A("Begin: Controller.action");
B("End: Controller.action");
C["'Decorator for registering custom actions\n\n\t\t@param description: Describe the LLM what the function does (better description == better function calling)\n\t\t'"];
D("return: self.registry.action(description, **kwargs)");
A --> C;
C --> D;
D --> B;
```

## `DOMTextNode.has_parent_with_highlight_index`

```mermaid
flowchart TD;
A("Begin: DOMTextNode.has_parent_with_highlight_index");
B("End: DOMTextNode.has_parent_with_highlight_index");
C["current = self.parent"];
I("return: False");
subgraph "Begin: while current is not None"
D[/"Begin: while current is not None"\];
E[\"End: while current is not None"/];
F{"if: current.highlight_index is not None ?"};
G("return: True");
H["current = current.parent"];
end
A --> C;
E --> I;
I --> B;
C --> D;
D --> F;
F -->|"T"| G;
F -->|"F"| H;
H --> E;
```

## `DOMTextNode.is_parent_in_viewport`

```mermaid
flowchart TD;
A("Begin: DOMTextNode.is_parent_in_viewport");
B("End: DOMTextNode.is_parent_in_viewport");
C{"if: self.parent is None ?"};
D("return: False");
E("return: self.parent.is_in_viewport");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `DOMTextNode.is_parent_top_element`

```mermaid
flowchart TD;
A("Begin: DOMTextNode.is_parent_top_element");
B("End: DOMTextNode.is_parent_top_element");
C{"if: self.parent is None ?"};
D("return: False");
E("return: self.parent.is_top_element");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `DOMElementNode.__repr__`

```mermaid
flowchart TD;
A("Begin: DOMElementNode.__repr__");
B("End: DOMElementNode.__repr__");
C["tag_str = f'<{self.tag_name}'"];
G["tag_str += '>'"];
H["extras = []"];
I{"if: self.is_interactive ?"};
J["extras.append('interactive')"];
K{"if: self.is_top_element ?"};
L["extras.append('top')"];
M{"if: self.shadow_root ?"};
N["extras.append('shadow-root')"];
O{"if: self.highlight_index is not None ?"};
P["extras.append(f'highlight:{self.highlight_index}')"];
Q{"if: self.is_in_viewport ?"};
R["extras.append('in-viewport')"];
S{"if: extras ?"};
T["tag_str += f" [{', '.join(extras)}]""];
U("return: tag_str");
subgraph "Begin: for (key, value) in self.attributes.items()"
D[/"Begin: for (key, value) in self.attributes.items()"\];
E[\"End: for (key, value) in self.attributes.items()"/];
F["tag_str += f' {key}="{value}"'"];
end
A --> C;
E --> G;
G --> H;
H --> I;
I -->|"T"| J;
J --> K;
I -->|"F"| K;
K -->|"T"| L;
L --> M;
K -->|"F"| M;
M -->|"T"| N;
N --> O;
M -->|"F"| O;
O -->|"T"| P;
P --> Q;
O -->|"F"| Q;
Q -->|"T"| R;
R --> S;
Q -->|"F"| S;
S -->|"T"| T;
T --> U;
S -->|"F"| U;
U --> B;
C --> D;
D --> F;
F --> E;
```

## `DOMElementNode.hash`

```mermaid
flowchart TD;
A("Begin: DOMElementNode.hash");
B("End: DOMElementNode.hash");
C("return: HistoryTreeProcessor._hash_dom_element(self)");
A --> C;
C --> B;
```

## `DOMElementNode.get_all_text_till_next_clickable_element`

```mermaid
flowchart TD;
A("Begin: DOMElementNode.get_all_text_till_next_clickable_element");
B("End: DOMElementNode.get_all_text_till_next_clickable_element");
C["text_parts = []"];
D{"if: max_depth != -1 and current_depth > max_depth ?"};
E("return: ");
F{"if: isinstance(node, DOMElementNode) and node != self and node.highlight_index is not None ?"};
G("return: ");
H{"if: isinstance(node, DOMTextNode) ?"};
I["text_parts.append(node.text)"];
J{"if: isinstance(node, DOMElementNode) ?"};
N["collect_text(self, 0)"];
O("return: '\n'.join(text_parts).strip()");
subgraph "Begin: for child in node.children"
K[/"Begin: for child in node.children"\];
L[\"End: for child in node.children"/];
M["collect_text(child, current_depth + 1)"];
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
H -->|"F"| J;
I --> N;
L --> N;
J -->|"F"| N;
N --> O;
O --> B;
J -->|"T"| K;
K --> M;
M --> L;
```

## `DOMElementNode.get_all_text_till_next_clickable_element.collect_text`

```mermaid
flowchart TD;
A("Begin: DOMElementNode.get_all_text_till_next_clickable_element.collect_text");
B("End: DOMElementNode.get_all_text_till_next_clickable_element.collect_text");
C{"if: max_depth != -1 and current_depth > max_depth ?"};
D("return: ");
E{"if: isinstance(node, DOMElementNode) and node != self and node.highlight_index is not None ?"};
F("return: ");
G{"if: isinstance(node, DOMTextNode) ?"};
H["text_parts.append(node.text)"];
I{"if: isinstance(node, DOMElementNode) ?"};
subgraph "Begin: for child in node.children"
J[/"Begin: for child in node.children"\];
K[\"End: for child in node.children"/];
L["collect_text(child, current_depth + 1)"];
end
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
G -->|"F"| I;
H --> B;
K --> B;
I -->|"F"| B;
I -->|"T"| J;
J --> L;
L --> K;
```

## `DOMElementNode.clickable_elements_to_string`

```mermaid
flowchart TD;
A("Begin: DOMElementNode.clickable_elements_to_string");
B("End: DOMElementNode.clickable_elements_to_string");
C["'Convert the processed DOM content to HTML.'"];
D["formatted_text = []"];
E{"if: isinstance(node, DOMElementNode) ?"};
F{"if: node.highlight_index is not None ?"};
G["attributes_str = ''"];
H["text = node.get_all_text_till_next_clickable_element()"];
I{"if: include_attributes ?"};
J["attributes = list(set([str(value) for key, value in node.attributes.items() if key in include_attributes and value != node.tag_name]))"];
K{"if: text in attributes ?"};
L["attributes.remove(text)"];
M["attributes_str = ';'.join(attributes)"];
N["line = f'[{node.highlight_index}]<{node.tag_name} '"];
O{"if: attributes_str ?"};
P["line += f'{attributes_str}'"];
Q{"if: text ?"};
R{"if: attributes_str ?"};
S["line += f'>{text}'"];
T["line += f'{text}'"];
U["line += '/>'"];
V["formatted_text.append(line)"];
Z{"if: isinstance(node, DOMTextNode) ?"};
AA{"if: not node.has_parent_with_highlight_index() and node.is_visible ?"};
AB["formatted_text.append(f'{node.text}')"];
AC["process_node(self, 0)"];
AD("return: '\n'.join(formatted_text)");
subgraph "Begin: for child in node.children"
W[/"Begin: for child in node.children"\];
X[\"End: for child in node.children"/];
Y["process_node(child, depth + 1)"];
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F -->|"T"| G;
G --> H;
H --> I;
I -->|"T"| J;
J --> K;
K -->|"T"| L;
L --> M;
K -->|"F"| M;
M --> N;
I -->|"F"| N;
N --> O;
O -->|"T"| P;
P --> Q;
O -->|"F"| Q;
Q -->|"T"| R;
R -->|"T"| S;
R -->|"F"| T;
S --> U;
T --> U;
Q -->|"F"| U;
U --> V;
E -->|"F"| Z;
Z -->|"T"| AA;
AA -->|"T"| AB;
X --> AC;
AB --> AC;
AA -->|"F"| AC;
Z -->|"F"| AC;
AC --> AD;
AD --> B;
V --> W;
F -->|"F"| W;
W --> Y;
Y --> X;
```

## `DOMElementNode.clickable_elements_to_string.process_node`

```mermaid
flowchart TD;
A("Begin: DOMElementNode.clickable_elements_to_string.process_node");
B("End: DOMElementNode.clickable_elements_to_string.process_node");
C{"if: isinstance(node, DOMElementNode) ?"};
D{"if: node.highlight_index is not None ?"};
E["attributes_str = ''"];
F["text = node.get_all_text_till_next_clickable_element()"];
G{"if: include_attributes ?"};
H["attributes = list(set([str(value) for key, value in node.attributes.items() if key in include_attributes and value != node.tag_name]))"];
I{"if: text in attributes ?"};
J["attributes.remove(text)"];
K["attributes_str = ';'.join(attributes)"];
L["line = f'[{node.highlight_index}]<{node.tag_name} '"];
M{"if: attributes_str ?"};
N["line += f'{attributes_str}'"];
O{"if: text ?"};
P{"if: attributes_str ?"};
Q["line += f'>{text}'"];
R["line += f'{text}'"];
S["line += '/>'"];
T["formatted_text.append(line)"];
X{"if: isinstance(node, DOMTextNode) ?"};
Y{"if: not node.has_parent_with_highlight_index() and node.is_visible ?"};
Z["formatted_text.append(f'{node.text}')"];
subgraph "Begin: for child in node.children"
U[/"Begin: for child in node.children"\];
V[\"End: for child in node.children"/];
W["process_node(child, depth + 1)"];
end
A --> C;
C -->|"T"| D;
D -->|"T"| E;
E --> F;
F --> G;
G -->|"T"| H;
H --> I;
I -->|"T"| J;
J --> K;
I -->|"F"| K;
K --> L;
G -->|"F"| L;
L --> M;
M -->|"T"| N;
N --> O;
M -->|"F"| O;
O -->|"T"| P;
P -->|"T"| Q;
P -->|"F"| R;
Q --> S;
R --> S;
O -->|"F"| S;
S --> T;
C -->|"F"| X;
X -->|"T"| Y;
Y -->|"T"| Z;
V --> B;
Z --> B;
Y -->|"F"| B;
X -->|"F"| B;
T --> U;
D -->|"F"| U;
U --> W;
W --> V;
```

## `DOMElementNode.get_file_upload_element`

```mermaid
flowchart TD;
A("Begin: DOMElementNode.get_file_upload_element");
B("End: DOMElementNode.get_file_upload_element");
C{"if: self.tag_name == 'input' and self.attributes.get('type') == 'file' ?"};
D("return: self");
K{"if: check_siblings and self.parent ?"};
R("return: None");
subgraph "Begin: for child in self.children"
E[/"Begin: for child in self.children"\];
F[\"End: for child in self.children"/];
G{"if: isinstance(child, DOMElementNode) ?"};
H["result = child.get_file_upload_element(check_siblings=False)"];
I{"if: result ?"};
J("return: result");
end
subgraph "Begin: for sibling in self.parent.children"
L[/"Begin: for sibling in self.parent.children"\];
M[\"End: for sibling in self.parent.children"/];
N{"if: sibling is not self and isinstance(sibling, DOMElementNode) ?"};
O["result = sibling.get_file_upload_element(check_siblings=False)"];
P{"if: result ?"};
Q("return: result");
end
A --> C;
C -->|"T"| D;
F --> K;
M --> R;
K -->|"F"| R;
R --> B;
C -->|"F"| E;
E --> G;
G -->|"T"| H;
H --> I;
I -->|"T"| J;
J --> F;
I -->|"F"| F;
G -->|"F"| F;
K -->|"T"| L;
L --> N;
N -->|"T"| O;
O --> P;
P -->|"T"| Q;
Q --> M;
P -->|"F"| M;
N -->|"F"| M;
```

## `DOMHistoryElement.to_dict`

```mermaid
flowchart TD;
A("Begin: DOMHistoryElement.to_dict");
B("End: DOMHistoryElement.to_dict");
C["page_coordinates = self.page_coordinates.model_dump() if self.page_coordinates else None"];
D["viewport_coordinates = self.viewport_coordinates.model_dump() if self.viewport_coordinates else None"];
E["viewport_info = self.viewport_info.model_dump() if self.viewport_info else None"];
F("return: {'tag_name': self.tag_name, 'xpath': self.xpath, 'highlight_index': self.highlight_index, 'entire_parent_branch_path': self.entire_parent_branch_path, 'attributes': self.attributes, 'shadow_root': self.shadow_root, 'css_selector': self.css_selector, 'page_coordinates': page_coordinates, 'viewport_coordinates': viewport_coordinates, 'viewport_info': viewport_info}");
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `HistoryTreeProcessor.convert_dom_element_to_history_element`

```mermaid
flowchart TD;
A("Begin: HistoryTreeProcessor.convert_dom_element_to_history_element");
B("End: HistoryTreeProcessor.convert_dom_element_to_history_element");
C["parent_branch_path = HistoryTreeProcessor._get_parent_branch_path(dom_element)"];
D["css_selector = BrowserContext._enhanced_css_selector_for_element(dom_element)"];
E("return: DOMHistoryElement(dom_element.tag_name, dom_element.xpath, dom_element.highlight_index, parent_branch_path, dom_element.attributes, dom_element.shadow_root, css_selector=css_selector, page_coordinates=dom_element.page_coordinates, viewport_coordinates=dom_element.viewport_coordinates, viewport_info=dom_element.viewport_info)");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `HistoryTreeProcessor.find_history_element_in_tree`

```mermaid
flowchart TD;
A("Begin: HistoryTreeProcessor.find_history_element_in_tree");
B("End: HistoryTreeProcessor.find_history_element_in_tree");
C["hashed_dom_history_element = HistoryTreeProcessor._hash_dom_history_element(dom_history_element)"];
D{"if: node.highlight_index is not None ?"};
E["hashed_node = HistoryTreeProcessor._hash_dom_element(node)"];
F{"if: hashed_node == hashed_dom_history_element ?"};
G("return: node");
N("return: None");
O("return: process_node(tree)");
subgraph "Begin: for child in node.children"
H[/"Begin: for child in node.children"\];
I[\"End: for child in node.children"/];
J{"if: isinstance(child, DOMElementNode) ?"};
K["result = process_node(child)"];
L{"if: result is not None ?"};
M("return: result");
end
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
F -->|"T"| G;
I --> N;
O --> B;
F -->|"F"| H;
D -->|"F"| H;
H --> J;
J -->|"T"| K;
K --> L;
L -->|"T"| M;
M --> I;
L -->|"F"| I;
J -->|"F"| I;
```

## `HistoryTreeProcessor.find_history_element_in_tree.process_node`

```mermaid
flowchart TD;
A("Begin: HistoryTreeProcessor.find_history_element_in_tree.process_node");
B("End: HistoryTreeProcessor.find_history_element_in_tree.process_node");
C{"if: node.highlight_index is not None ?"};
D["hashed_node = HistoryTreeProcessor._hash_dom_element(node)"];
E{"if: hashed_node == hashed_dom_history_element ?"};
F("return: node");
M("return: None");
subgraph "Begin: for child in node.children"
G[/"Begin: for child in node.children"\];
H[\"End: for child in node.children"/];
I{"if: isinstance(child, DOMElementNode) ?"};
J["result = process_node(child)"];
K{"if: result is not None ?"};
L("return: result");
end
A --> C;
C -->|"T"| D;
D --> E;
E -->|"T"| F;
H --> M;
M --> B;
E -->|"F"| G;
C -->|"F"| G;
G --> I;
I -->|"T"| J;
J --> K;
K -->|"T"| L;
L --> H;
K -->|"F"| H;
I -->|"F"| H;
```

## `HistoryTreeProcessor.compare_history_element_and_dom_element`

```mermaid
flowchart TD;
A("Begin: HistoryTreeProcessor.compare_history_element_and_dom_element");
B("End: HistoryTreeProcessor.compare_history_element_and_dom_element");
C["hashed_dom_history_element = HistoryTreeProcessor._hash_dom_history_element(dom_history_element)"];
D["hashed_dom_element = HistoryTreeProcessor._hash_dom_element(dom_element)"];
E("return: hashed_dom_history_element == hashed_dom_element");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `HistoryTreeProcessor._hash_dom_history_element`

```mermaid
flowchart TD;
A("Begin: HistoryTreeProcessor._hash_dom_history_element");
B("End: HistoryTreeProcessor._hash_dom_history_element");
C["branch_path_hash = HistoryTreeProcessor._parent_branch_path_hash(dom_history_element.entire_parent_branch_path)"];
D["attributes_hash = HistoryTreeProcessor._attributes_hash(dom_history_element.attributes)"];
E["xpath_hash = HistoryTreeProcessor._xpath_hash(dom_history_element.xpath)"];
F("return: HashedDomElement(branch_path_hash, attributes_hash, xpath_hash)");
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `HistoryTreeProcessor._hash_dom_element`

```mermaid
flowchart TD;
A("Begin: HistoryTreeProcessor._hash_dom_element");
B("End: HistoryTreeProcessor._hash_dom_element");
C["parent_branch_path = HistoryTreeProcessor._get_parent_branch_path(dom_element)"];
D["branch_path_hash = HistoryTreeProcessor._parent_branch_path_hash(parent_branch_path)"];
E["attributes_hash = HistoryTreeProcessor._attributes_hash(dom_element.attributes)"];
F["xpath_hash = HistoryTreeProcessor._xpath_hash(dom_element.xpath)"];
G("return: HashedDomElement(branch_path_hash, attributes_hash, xpath_hash)");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `HistoryTreeProcessor._get_parent_branch_path`

```mermaid
flowchart TD;
A("Begin: HistoryTreeProcessor._get_parent_branch_path");
B("End: HistoryTreeProcessor._get_parent_branch_path");
C["parents: list[DOMElementNode] = []"];
D["current_element: DOMElementNode = dom_element"];
I["parents.reverse()"];
J("return: [parent.tag_name for parent in parents]");
subgraph "Begin: while current_element.parent is not None"
E[/"Begin: while current_element.parent is not None"\];
F[\"End: while current_element.parent is not None"/];
G["parents.append(current_element)"];
H["current_element = current_element.parent"];
end
A --> C;
C --> D;
F --> I;
I --> J;
J --> B;
D --> E;
E --> G;
G --> H;
H --> F;
```

## `HistoryTreeProcessor._parent_branch_path_hash`

```mermaid
flowchart TD;
A("Begin: HistoryTreeProcessor._parent_branch_path_hash");
B("End: HistoryTreeProcessor._parent_branch_path_hash");
C["parent_branch_path_string = '/'.join(parent_branch_path)"];
D("return: hashlib.sha256(parent_branch_path_string.encode()).hexdigest()");
A --> C;
C --> D;
D --> B;
```

## `HistoryTreeProcessor._attributes_hash`

```mermaid
flowchart TD;
A("Begin: HistoryTreeProcessor._attributes_hash");
B("End: HistoryTreeProcessor._attributes_hash");
C["attributes_string = ''.join(f'{key}={value}' for key, value in attributes.items())"];
D("return: hashlib.sha256(attributes_string.encode()).hexdigest()");
A --> C;
C --> D;
D --> B;
```

## `HistoryTreeProcessor._xpath_hash`

```mermaid
flowchart TD;
A("Begin: HistoryTreeProcessor._xpath_hash");
B("End: HistoryTreeProcessor._xpath_hash");
C("return: hashlib.sha256(xpath.encode()).hexdigest()");
A --> C;
C --> B;
```

## `HistoryTreeProcessor._text_hash`

```mermaid
flowchart TD;
A("Begin: HistoryTreeProcessor._text_hash");
B("End: HistoryTreeProcessor._text_hash");
C["' '"];
D["text_string = dom_element.get_all_text_till_next_clickable_element()"];
E("return: hashlib.sha256(text_string.encode()).hexdigest()");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `DomService.__init__`

```mermaid
flowchart TD;
A("Begin: DomService.__init__");
B("End: DomService.__init__");
C["self.page = page"];
D["self.xpath_cache = {}"];
E["self.js_code = resources.read_text('browser_use.dom', 'buildDomTree.js')"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `DomService._parse_node`

```mermaid
flowchart TD;
A("Begin: DomService._parse_node");
B("End: DomService._parse_node");
C{"if: not node_data ?"};
D("return: (None, [])");
E{"if: node_data.get('type') == 'TEXT_NODE' ?"};
F["text_node = DOMTextNode(text=node_data['text'], is_visible=node_data['isVisible'], parent=None)"];
G("return: (text_node, [])");
H["viewport_info = None"];
I{"if: 'viewport' in node_data ?"};
J["viewport_info = ViewportInfo(width=node_data['viewport']['width'], height=node_data['viewport']['height'])"];
K["element_node = DOMElementNode(tag_name=node_data['tagName'], xpath=node_data['xpath'], attributes=node_data.get('attributes', {}), children=[], is_visible=node_data.get('isVisible', False), is_interactive=node_data.get('isInteractive', False), is_top_element=node_data.get('isTopElement', False), is_in_viewport=node_data.get('isInViewport', False), highlight_index=node_data.get('highlightIndex'), shadow_root=node_data.get('shadowRoot', False), parent=None, viewport_info=viewport_info)"];
L["children_ids = node_data.get('children', [])"];
M("return: (element_node, children_ids)");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
F --> G;
E -->|"F"| H;
H --> I;
I -->|"T"| J;
J --> K;
I -->|"F"| K;
K --> L;
L --> M;
M --> B;
```

## `time_execution_sync`

```mermaid
flowchart TD;
A("Begin: time_execution_sync");
B("End: time_execution_sync");
C["start_time = time.time()"];
D["result = func(*args, **kwargs)"];
E["execution_time = time.time() - start_time"];
F["logger.debug(f'{additional_text} Execution time: {execution_time:.2f} seconds')"];
G("return: result");
H("return: wrapper");
I("return: decorator");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
I --> B;
```

## `time_execution_sync.decorator`

```mermaid
flowchart TD;
A("Begin: time_execution_sync.decorator");
B("End: time_execution_sync.decorator");
C["start_time = time.time()"];
D["result = func(*args, **kwargs)"];
E["execution_time = time.time() - start_time"];
F["logger.debug(f'{additional_text} Execution time: {execution_time:.2f} seconds')"];
G("return: result");
H("return: wrapper");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
H --> B;
```

## `time_execution_sync.decorator.wrapper`

```mermaid
flowchart TD;
A("Begin: time_execution_sync.decorator.wrapper");
B("End: time_execution_sync.decorator.wrapper");
C["start_time = time.time()"];
D["result = func(*args, **kwargs)"];
E["execution_time = time.time() - start_time"];
F["logger.debug(f'{additional_text} Execution time: {execution_time:.2f} seconds')"];
G("return: result");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `time_execution_async`

```mermaid
flowchart TD;
A("Begin: time_execution_async");
B("End: time_execution_async");
C["start_time = time.time()"];
D["result = await func(*args, **kwargs)"];
E["execution_time = time.time() - start_time"];
F["logger.debug(f'{additional_text} Execution time: {execution_time:.2f} seconds')"];
G("return: result");
H("return: wrapper");
I("return: decorator");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
I --> B;
```

## `time_execution_async.decorator`

```mermaid
flowchart TD;
A("Begin: time_execution_async.decorator");
B("End: time_execution_async.decorator");
C["start_time = time.time()"];
D["result = await func(*args, **kwargs)"];
E["execution_time = time.time() - start_time"];
F["logger.debug(f'{additional_text} Execution time: {execution_time:.2f} seconds')"];
G("return: result");
H("return: wrapper");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
H --> B;
```

## `singleton`

```mermaid
flowchart TD;
A("Begin: singleton");
B("End: singleton");
C["instance = [None]"];
D{"if: instance[0] is None ?"};
E["instance[0] = cls(*args, **kwargs)"];
F("return: instance[0]");
G("return: wrapper");
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| F;
G --> B;
```

## `singleton.wrapper`

```mermaid
flowchart TD;
A("Begin: singleton.wrapper");
B("End: singleton.wrapper");
C{"if: instance[0] is None ?"};
D["instance[0] = cls(*args, **kwargs)"];
E("return: instance[0]");
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E --> B;
```

## `addLoggingLevel`

```mermaid
flowchart TD;
A("Begin: addLoggingLevel");
B("End: addLoggingLevel");
C["\n\tComprehensively adds a new logging level to the `logging` module and the\n\tcurrently configured logging class.\n\n\t`levelName` becomes an attribute of the `logging` module with the value\n\t`levelNum`. `methodName` becomes a convenience method for both `logging`\n\titself and the class returned by `logging.getLoggerClass()` (usually just\n\t`logging.Logger`). If `methodName` is not specified, `levelName.lower()` is\n\tused.\n\n\tTo avoid accidental clobberings of existing attributes, this method will\n\traise an `AttributeError` if the level name is already an attribute of the\n\t`logging` module or if the method name is already present\n\n\tExample\n\t-------\n\t>>> addLoggingLevel('TRACE', logging.DEBUG - 5)\n\t>>> logging.getLogger(__name__).setLevel('TRACE')\n\t>>> logging.getLogger(__name__).trace('that worked')\n\t>>> logging.trace('so did this')\n\t>>> logging.TRACE\n\t5\n\n\t"];
D{"if: not methodName ?"};
E["methodName = levelName.lower()"];
F{"if: hasattr(logging, levelName) ?"};
G("raise AttributeError('{} already defined in logging module'.format(levelName))");
H{"if: hasattr(logging, methodName) ?"};
I("raise AttributeError('{} already defined in logging module'.format(methodName))");
J{"if: hasattr(logging.getLoggerClass(), methodName) ?"};
K("raise AttributeError('{} already defined in logger class'.format(methodName))");
L{"if: self.isEnabledFor(levelNum) ?"};
M["self._log(levelNum, message, args, **kwargs)"];
N["logging.log(levelNum, message, *args, **kwargs)"];
O["logging.addLevelName(levelNum, levelName)"];
P["setattr(logging, levelName, levelNum)"];
Q["setattr(logging.getLoggerClass(), methodName, logForLevel)"];
R["setattr(logging, methodName, logToRoot)"];
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
H -->|"F"| J;
J -->|"T"| K;
J -->|"F"| L;
L -->|"T"| M;
M --> N;
L -->|"F"| N;
N --> O;
O --> P;
P --> Q;
Q --> R;
R --> B;
```

## `addLoggingLevel.logForLevel`

```mermaid
flowchart TD;
A("Begin: addLoggingLevel.logForLevel");
B("End: addLoggingLevel.logForLevel");
C{"if: self.isEnabledFor(levelNum) ?"};
D["self._log(levelNum, message, args, **kwargs)"];
A --> C;
C -->|"T"| D;
D --> B;
C -->|"F"| B;
```

## `addLoggingLevel.logToRoot`

```mermaid
flowchart TD;
A("Begin: addLoggingLevel.logToRoot");
B("End: addLoggingLevel.logToRoot");
C["logging.log(levelNum, message, *args, **kwargs)"];
A --> C;
C --> B;
```

## `setup_logging`

```mermaid
flowchart TD;
A("Begin: setup_logging");
B("End: setup_logging");
F{"except AttributeError ?"};
G["log_type = os.getenv('BROWSER_USE_LOGGING_LEVEL', 'info').lower()"];
H{"if: logging.getLogger().hasHandlers() ?"};
I("return: ");
J["root = logging.getLogger()"];
K["root.handlers = []"];
L{"if: type(record.name) == str and record.name.startswith('browser_use.') ?"};
M["record.name = record.name.split('.')[-2]"];
N("return: super().format(record)");
O["console = logging.StreamHandler(sys.stdout)"];
P{"if: log_type == 'result' ?"};
Q["console.setLevel('RESULT')"];
R["console.setFormatter(BrowserUseFormatter('%(message)s'))"];
S["console.setFormatter(BrowserUseFormatter('%(levelname)-8s [%(name)s] %(message)s'))"];
T["root.addHandler(console)"];
U{"if: log_type == 'result' ?"};
V["root.setLevel('RESULT')"];
W{"if: log_type == 'debug' ?"};
X["root.setLevel(logging.DEBUG)"];
Y["root.setLevel(logging.INFO)"];
Z["browser_use_logger = logging.getLogger('browser_use')"];
AA["browser_use_logger.propagate = False"];
AB["browser_use_logger.addHandler(console)"];
AC["browser_use_logger.setLevel(root.level)"];
AD["logger = logging.getLogger('browser_use')"];
AE["logger.info('BrowserUse logging setup complete with level %s', log_type)"];
subgraph "Begin: try"
C[/"Begin: try"\];
D[\"End: try"/];
E["addLoggingLevel('RESULT', 35)"];
end
subgraph "Begin: for logger in ['WDM', 'httpx', 'selenium', 'playwright', 'urllib3', 'asyncio', 'langchain', 'openai', 'httpcore', 'charset_normalizer', 'anthropic._base_client', 'PIL.PngImagePlugin', 'trafilatura.htmlprocessing', 'trafilatura']"
AF[/"Begin: for logger in ['WDM', 'httpx', 'selenium', 'playwright', 'urllib3', 'asyncio', 'langchain', 'openai', 'httpcore', 'charset_normalizer', 'anthropic._base_client', 'PIL.PngImagePlugin', 'trafilatura.htmlprocessing', 'trafilatura']"\];
AG[\"End: for logger in ['WDM', 'httpx', 'selenium', 'playwright', 'urllib3', 'asyncio', 'langchain', 'openai', 'httpcore', 'charset_normalizer', 'anthropic._base_client', 'PIL.PngImagePlugin', 'trafilatura.htmlprocessing', 'trafilatura']"/];
AH["third_party = logging.getLogger(logger)"];
AI["third_party.setLevel(logging.ERROR)"];
AJ["third_party.propagate = False"];
end
D --> F;
F -->|"T"| G;
F -->|"F"| G;
G --> H;
H -->|"T"| I;
H -->|"F"| J;
J --> K;
K --> L;
L -->|"T"| M;
M --> N;
L -->|"F"| N;
O --> P;
P -->|"T"| Q;
Q --> R;
P -->|"F"| S;
R --> T;
S --> T;
T --> U;
U -->|"T"| V;
U -->|"F"| W;
W -->|"T"| X;
W -->|"F"| Y;
V --> Z;
X --> Z;
Y --> Z;
Z --> AA;
AA --> AB;
AB --> AC;
AC --> AD;
AD --> AE;
AG --> B;
A --> C;
C --> E;
E --> D;
AE --> AF;
AF --> AH;
AH --> AI;
AI --> AJ;
AJ --> AG;
```

## `setup_logging.BrowserUseFormatter.format`

```mermaid
flowchart TD;
A("Begin: setup_logging.BrowserUseFormatter.format");
B("End: setup_logging.BrowserUseFormatter.format");
C{"if: type(record.name) == str and record.name.startswith('browser_use.') ?"};
D["record.name = record.name.split('.')[-2]"];
E("return: super().format(record)");
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E --> B;
```
