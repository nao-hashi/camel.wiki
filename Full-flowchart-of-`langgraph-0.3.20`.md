## `task`

```mermaid
flowchart TD;
A("Begin: task");
B("End: task");
C["..."];
A --> C;
C --> B;
```

## `task`

```mermaid
flowchart TD;
A("Begin: task");
B("End: task");
C["..."];
A --> C;
C --> B;
```

## `task`

```mermaid
flowchart TD;
A("Begin: task");
B("End: task");
C["'Define a LangGraph task using the `task` decorator.\n\n    !!! important Requires python 3.11 or higher for async functions\n        The `task` decorator supports both sync and async functions. To use async\n        functions, ensure that you are using Python 3.11 or higher.\n\n    Tasks can only be called from within an [entrypoint][langgraph.func.entrypoint] or\n    from within a StateGraph. A task can be called like a regular function with the\n    following differences:\n\n    - When a checkpointer is enabled, the function inputs and outputs must be serializable.\n    - The decorated function can only be called from within an entrypoint or StateGraph.\n    - Calling the function produces a future. This makes it easy to parallelize tasks.\n\n    Args:\n        retry: An optional retry policy to use for the task in case of a failure.\n\n    Returns:\n        A callable function when used as a decorator.\n\n    Example: Sync Task\n        ```python\n        from langgraph.func import entrypoint, task\n\n        @task\n        def add_one(a: int) -> int:\n            return a + 1\n\n        @entrypoint()\n        def add_one(numbers: list[int]) -> list[int]:\n            futures = [add_one(n) for n in numbers]\n            results = [f.result() for f in futures]\n            return results\n\n        # Call the entrypoint\n        add_one.invoke([1, 2, 3])  # Returns [2, 3, 4]\n        ```\n\n    Example: Async Task\n        ```python\n        import asyncio\n        from langgraph.func import entrypoint, task\n\n        @task\n        async def add_one(a: int) -> int:\n            return a + 1\n\n        @entrypoint()\n        async def add_one(numbers: list[int]) -> list[int]:\n            futures = [add_one(n) for n in numbers]\n            return asyncio.gather(*futures)\n\n        # Call the entrypoint\n        await add_one.ainvoke([1, 2, 3])  # Returns [2, 3, 4]\n        ```\n    '"];
D{"if: name is not None ?"};
E{"if: hasattr(func, '__func__') ?"};
F["instance_method = functools.partial(func.__func__, func.__self__)"];
G["instance_method.__name__ = name"];
H["func = instance_method"];
I["func.__name__ = name"];
J["call_func = functools.partial(call, func, retry=retry)"];
K["object.__setattr__(call_func, '_is_pregel_task', True)"];
L("return: functools.update_wrapper(call_func, func)");
M{"if: __func_or_none__ is not None ?"};
N("return: decorator(__func_or_none__)");
O("return: decorator");
A --> C;
C --> D;
D -->|"T"| E;
E -->|"T"| F;
F --> G;
G --> H;
E -->|"F"| I;
H --> J;
I --> J;
D -->|"F"| J;
J --> K;
K --> L;
M -->|"T"| N;
M -->|"F"| O;
O --> B;
```

## `task.decorator`

```mermaid
flowchart TD;
A("Begin: task.decorator");
B("End: task.decorator");
C{"if: name is not None ?"};
D{"if: hasattr(func, '__func__') ?"};
E["instance_method = functools.partial(func.__func__, func.__self__)"];
F["instance_method.__name__ = name"];
G["func = instance_method"];
H["func.__name__ = name"];
I["call_func = functools.partial(call, func, retry=retry)"];
J["object.__setattr__(call_func, '_is_pregel_task', True)"];
K("return: functools.update_wrapper(call_func, func)");
A --> C;
C -->|"T"| D;
D -->|"T"| E;
E --> F;
F --> G;
D -->|"F"| H;
G --> I;
H --> I;
C -->|"F"| I;
I --> J;
J --> K;
K --> B;
```

## `entrypoint.__init__`

```mermaid
flowchart TD;
A("Begin: entrypoint.__init__");
B("End: entrypoint.__init__");
C["'Initialize the entrypoint decorator.'"];
D["self.checkpointer = checkpointer"];
E["self.store = store"];
F["self.config_schema = config_schema"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `entrypoint.__call__`

```mermaid
flowchart TD;
A("Begin: entrypoint.__call__");
B("End: entrypoint.__call__");
C["'Convert a function into a Pregel graph.\n\n        Args:\n            func: The function to convert. Support both sync and async functions.\n\n        Returns:\n            A Pregel graph.\n        '"];
D{"if: inspect.isgeneratorfunction(func) or inspect.isasyncgenfunction(func) ?"};
E("raise NotImplementedError('Generators are not supported in the Functional API.')");
F["bound = get_runnable_for_entrypoint(func)"];
G["stream_mode: StreamMode = 'updates'"];
H["sig = inspect.signature(func)"];
I["first_parameter_name = next(iter(sig.parameters.keys()), None)"];
J{"if: not first_parameter_name ?"};
K("raise ValueError('Entrypoint function must have at least one parameter')");
L["input_type = sig.parameters[first_parameter_name].annotation if sig.parameters[first_parameter_name].annotation is not inspect.Signature.empty else Any"];
M["'Extract the return_ value the entrypoint.final object or passthrough.'"];
N("return: value.value if isinstance(value, entrypoint.final) else value");
O["'Get save value from the entrypoint.final object or passthrough.'"];
P("return: value.save if isinstance(value, entrypoint.final) else value");
Q["(output_type, save_type) = (Any, Any)"];
R{"if: sig.return_annotation is not inspect.Signature.empty ?"};
S{"if: sig.return_annotation is entrypoint.final ?"};
T["output_type, save_type = Any"];
U["origin = get_origin(sig.return_annotation)"];
V{"if: origin is entrypoint.final ?"};
W["type_annotations = get_args(sig.return_annotation)"];
X{"if: len(type_annotations) != 2 ?"};
Y("raise TypeError('Please an annotation for both the return_ and the save values.For example, `-> entrypoint.final[int, str]` would assign a return_ a type of `int` and save the type `str`.')");
Z["(output_type, save_type) = get_args(sig.return_annotation)"];
AA["output_type, save_type = sig.return_annotation"];
AB("return: Pregel(nodes={func.__name__: PregelNode(bound=bound, triggers=[START], channels=[START], writers=[ChannelWrite([ChannelWriteEntry(END, mapper=_pluck_return_value), ChannelWriteEntry(PREVIOUS, mapper=_pluck_save_value)], tags=[TAG_HIDDEN])])}, channels={START: EphemeralValue(input_type), END: LastValue(output_type, END), PREVIOUS: LastValue(save_type, PREVIOUS)}, input_channels=START, output_channels=END, stream_channels=END, stream_mode=stream_mode, stream_eager=True, checkpointer=self.checkpointer, store=self.store, config_type=self.config_schema)");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F --> G;
G --> H;
H --> I;
I --> J;
J -->|"T"| K;
J -->|"F"| L;
L --> M;
M --> N;
O --> P;
Q --> R;
R -->|"T"| S;
S -->|"T"| T;
S -->|"F"| U;
U --> V;
V -->|"T"| W;
W --> X;
X -->|"T"| Y;
X -->|"F"| Z;
V -->|"F"| AA;
T --> AB;
Z --> AB;
AA --> AB;
R -->|"F"| AB;
AB --> B;
```

## `entrypoint.__call__._pluck_return_value`

```mermaid
flowchart TD;
A("Begin: entrypoint.__call__._pluck_return_value");
B("End: entrypoint.__call__._pluck_return_value");
C["'Extract the return_ value the entrypoint.final object or passthrough.'"];
D("return: value.value if isinstance(value, entrypoint.final) else value");
A --> C;
C --> D;
D --> B;
```

## `entrypoint.__call__._pluck_save_value`

```mermaid
flowchart TD;
A("Begin: entrypoint.__call__._pluck_save_value");
B("End: entrypoint.__call__._pluck_save_value");
C["'Get save value from the entrypoint.final object or passthrough.'"];
D("return: value.save if isinstance(value, entrypoint.final) else value");
A --> C;
C --> D;
D --> B;
```

## `Semaphore.wait`

```mermaid
flowchart TD;
A("Begin: Semaphore.wait");
B("End: Semaphore.wait");
C["Block until the semaphore can be acquired, but don't acquire it."];
D{"if: not blocking and timeout is not None ?"};
E("raise ValueError("can't specify timeout for non-blocking acquire")");
F["rc = False"];
G["endtime = None"];
U("return: rc");
subgraph "Begin: with self._cond"
H[/"Begin: with self._cond"\];
I[\"End: with self._cond"/];
subgraph "Begin: while self._value == 0"
J[/"Begin: while self._value == 0"\];
K[\"End: while self._value == 0"/];
L{"if: not blocking ?"};
M["break"];
N{"if: timeout is not None ?"};
O{"if: endtime is None ?"};
P["endtime = monotonic() + timeout"];
Q["timeout = endtime - monotonic()"];
R{"if: timeout <= 0 ?"};
S["break"];
T["self._cond.wait(timeout)"];
end
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F --> G;
I --> U;
U --> B;
G --> H;
K --> I;
H --> J;
J --> L;
L -->|"T"| M;
M --> K;
L -->|"F"| N;
N -->|"T"| O;
O -->|"T"| P;
O -->|"F"| Q;
Q --> R;
R -->|"T"| S;
S --> K;
P --> T;
R -->|"F"| T;
N -->|"F"| T;
T --> K;
```

## `SyncQueue.__init__`

```mermaid
flowchart TD;
A("Begin: SyncQueue.__init__");
B("End: SyncQueue.__init__");
C["self._queue = deque()"];
D["self._count = Semaphore(0)"];
A --> C;
C --> D;
D --> B;
```

## `SyncQueue.put`

```mermaid
flowchart TD;
A("Begin: SyncQueue.put");
B("End: SyncQueue.put");
C["Put the item on the queue.\n\n        The optional 'block' and 'timeout' arguments are ignored, as this method\n        never blocks.  They are provided for compatibility with the Queue class.\n        "];
D["self._queue.append(item)"];
E["self._count.release()"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `SyncQueue.get`

```mermaid
flowchart TD;
A("Begin: SyncQueue.get");
B("End: SyncQueue.get");
C["Remove and return an item from the queue.\n\n        If optional args 'block' is true and 'timeout' is None (the default),\n        block if necessary until an item is available. If 'timeout' is\n        a non-negative number, it blocks at most 'timeout' seconds and raises\n        the Empty exception if no item was available within that time.\n        Otherwise ('block' is false), return an item if one is immediately\n        available, else raise the Empty exception ('timeout' is ignored\n        in that case).\n        "];
D{"if: timeout is not None and timeout < 0 ?"};
E("raise ValueError("'timeout' must be a non-negative number")");
F{"if: not self._count.acquire(block, timeout) ?"};
G("raise queue.Empty");
K{"except IndexError ?"};
L("raise queue.Empty");
subgraph "Begin: try"
H[/"Begin: try"\];
I[\"End: try"/];
J("return: self._queue.popleft()");
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
I --> K;
K -->|"T"| L;
L --> B;
K -->|"F"| B;
F -->|"F"| H;
H --> J;
J --> I;
```

## `SyncQueue.wait`

```mermaid
flowchart TD;
A("Begin: SyncQueue.wait");
B("End: SyncQueue.wait");
C["If queue is empty, wait until an item maybe is available,\n        but don't consume it.\n        "];
D{"if: timeout is not None and timeout < 0 ?"};
E("raise ValueError("'timeout' must be a non-negative number")");
F["self._count.wait(block, timeout)"];
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F --> B;
```

## `SyncQueue.empty`

```mermaid
flowchart TD;
A("Begin: SyncQueue.empty");
B("End: SyncQueue.empty");
C["'Return True if the queue is empty, False otherwise (not reliable!).'"];
D("return: len(self._queue) == 0");
A --> C;
C --> D;
D --> B;
```

## `SyncQueue.qsize`

```mermaid
flowchart TD;
A("Begin: SyncQueue.qsize");
B("End: SyncQueue.qsize");
C["'Return the approximate size of the queue (not reliable!).'"];
D("return: len(self._queue)");
A --> C;
C --> D;
D --> B;
```

## `_is_optional_type`

```mermaid
flowchart TD;
A("Begin: _is_optional_type");
B("End: _is_optional_type");
C["'Check if a type is Optional.'"];
D{"if: hasattr(type_, '__origin__') and hasattr(type_, '__args__') ?"};
E["origin = get_origin(type_)"];
F{"if: origin is Optional ?"};
G("return: True");
H{"if: origin is Union ?"};
I("return: any(arg is type(None) or _is_optional_type(arg) for arg in type_.__args__)");
J{"if: origin is Annotated ?"};
K("return: _is_optional_type(type_.__args__[0])");
L("return: origin is None");
M{"if: hasattr(type_, '__bound__') and type_.__bound__ is not None ?"};
N("return: _is_optional_type(type_.__bound__)");
O("return: type_ is None");
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
H -->|"F"| J;
J -->|"T"| K;
J -->|"F"| L;
D -->|"F"| M;
M -->|"T"| N;
M -->|"F"| O;
O --> B;
```

## `_is_required_type`

```mermaid
flowchart TD;
A("Begin: _is_required_type");
B("End: _is_required_type");
C["'Check if an annotation is marked as Required/NotRequired.\n\n    Returns:\n        - True if required\n        - False if not required\n        - None if not annotated with either\n    '"];
D["origin = get_origin(type_)"];
E{"if: origin is Required ?"};
F("return: True");
G{"if: origin is NotRequired ?"};
H("return: False");
I{"if: origin is Annotated or getattr(origin, '__args__', None) ?"};
J("return: _is_required_type(type_.__args__[0])");
K("return: None");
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

## `_is_readonly_type`

```mermaid
flowchart TD;
A("Begin: _is_readonly_type");
B("End: _is_readonly_type");
C["'Check if an annotation is marked as ReadOnly.\n\n    Returns:\n        - True if is read only\n        - False if not read only\n    '"];
D["origin = get_origin(type_)"];
E{"if: origin is Annotated ?"};
F("return: _is_readonly_type(type_.__args__[0])");
G{"if: origin is ReadOnly ?"};
H("return: True");
I("return: False");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
G -->|"F"| I;
I --> B;
```

## `get_field_default`

```mermaid
flowchart TD;
A("Begin: get_field_default");
B("End: get_field_default");
C["'Determine the default value for a field in a state schema.\n\n    This is based on:\n        If TypedDict:\n            - Required/NotRequired\n            - total=False -> everything optional\n        - Type annotation (Optional/Union[None])\n    '"];
D["optional_keys = getattr(schema, '__optional_keys__', _DEFAULT_KEYS)"];
E["irq = _is_required_type(type_)"];
F{"if: name in optional_keys ?"};
G{"if: irq ?"};
H("return: ...");
I("return: None");
J{"if: irq is not None ?"};
K{"if: irq ?"};
L("return: ...");
M("return: None");
N{"if: dataclasses.is_dataclass(schema) ?"};
O["field_info = next((f for f in dataclasses.fields(schema) if f.name == name), None)"];
P{"if: field_info ?"};
Q{"if: field_info.default is not dataclasses.MISSING and field_info.default is not ... ?"};
R("return: field_info.default");
S{"if: field_info.default_factory is not dataclasses.MISSING ?"};
T("return: field_info.default_factory()");
U{"if: _is_optional_type(type_) ?"};
V("return: None");
W("return: ...");
A --> C;
C --> D;
D --> E;
E --> F;
F -->|"T"| G;
G -->|"T"| H;
G -->|"F"| I;
F -->|"F"| J;
J -->|"T"| K;
K -->|"T"| L;
K -->|"F"| M;
J -->|"F"| N;
N -->|"T"| O;
O --> P;
P -->|"T"| Q;
Q -->|"T"| R;
Q -->|"F"| S;
S -->|"T"| T;
S -->|"F"| U;
P -->|"F"| U;
N -->|"F"| U;
U -->|"T"| V;
U -->|"F"| W;
W --> B;
```

## `get_enhanced_type_hints`

```mermaid
flowchart TD;
A("Begin: get_enhanced_type_hints");
B("End: get_enhanced_type_hints");
C["'Attempt to extract default values and descriptions from provided type, used for config schema.'"];
subgraph "Begin: for (name, typ) in get_type_hints(type).items()"
D[/"Begin: for (name, typ) in get_type_hints(type).items()"\];
E[\"End: for (name, typ) in get_type_hints(type).items()"/];
F["default = None"];
G["description = None"];
R{"except (AttributeError, KeyError, TypeError) ?"};
Y{"except (AttributeError, KeyError, TypeError) ?"};
Z["(yield (name, typ, default, description))"];
subgraph "Begin: try"
H[/"Begin: try"\];
I[\"End: try"/];
J{"if: hasattr(type, '__fields__') and name in type.__fields__ ?"};
K["field = type.__fields__[name]"];
L{"if: hasattr(field, 'description') and field.description is not None ?"};
M["description = field.description"];
N{"if: hasattr(field, 'default') and field.default is not None ?"};
O["default = field.default"];
P{"if: hasattr(default, '__class__') and getattr(default.__class__, '__name__', '') == 'PydanticUndefinedType' ?"};
Q["default = None"];
end
subgraph "Begin: try"
S[/"Begin: try"\];
T[\"End: try"/];
U{"if: hasattr(type, '__dict__') ?"};
V["type_dict = getattr(type, '__dict__')"];
W{"if: name in type_dict ?"};
X["default = type_dict[name]"];
end
end
A --> C;
E --> B;
C --> D;
D --> F;
F --> G;
I --> R;
T --> Y;
Y -->|"T"| Z;
Y -->|"F"| Z;
Z --> E;
G --> H;
H --> J;
J -->|"T"| K;
K --> L;
L -->|"T"| M;
M --> N;
L -->|"F"| N;
N -->|"T"| O;
O --> P;
P -->|"T"| Q;
Q --> I;
P -->|"F"| I;
N -->|"F"| I;
J -->|"F"| I;
R -->|"T"| S;
R -->|"F"| S;
S --> U;
U -->|"T"| V;
V --> W;
W -->|"T"| X;
X --> T;
W -->|"F"| T;
U -->|"F"| T;
```

## `create_model`

```mermaid
flowchart TD;
A("Begin: create_model");
B("End: create_model");
C["'Create a pydantic model with the given field definitions.\n\n    Args:\n        model_name: The name of the model.\n        field_definitions: The field definitions for the model.\n        root: Type for a root model (RootModel)\n    '"];
G{"except ImportError ?"};
H["v1_kwargs = {}"];
I{"if: root is not None ?"};
J["v1_kwargs['__root__'] = root"];
K("return: create_model(model_name, **v1_kwargs, **field_definitions or {})");
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F("return: create_model_v2(model_name, field_definitions=field_definitions, root=root)");
end
A --> C;
E --> G;
G -->|"T"| H;
H --> I;
I -->|"T"| J;
J --> K;
I -->|"F"| K;
K --> B;
G -->|"F"| B;
C --> D;
D --> F;
F --> E;
```

## `is_supported_by_pydantic`

```mermaid
flowchart TD;
A("Begin: is_supported_by_pydantic");
B("End: is_supported_by_pydantic");
C["'Check if a given complex type is supported by pydantic.\n\n    This will return False for primitive types like int, str, etc.\n\n    The check is meant for container types like dataclasses, TypedDicts, etc.\n    '"];
D{"if: is_dataclass(type_) ?"};
E("return: True");
F{"if: isinstance(type_, type) and issubclass(type_, BaseModel) ?"};
G("return: True");
H{"if: hasattr(type_, '__orig_bases__') ?"};
P("return: False");
subgraph "Begin: for base in type_.__orig_bases__"
I[/"Begin: for base in type_.__orig_bases__"\];
J[\"End: for base in type_.__orig_bases__"/];
K{"if: base is typing_extensions.TypedDict ?"};
L("return: True");
M{"if: base is typing.TypedDict ?"};
N{"if: sys.version_info >= (3, 12) ?"};
O("return: True");
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
J --> P;
H -->|"F"| P;
P --> B;
H -->|"T"| I;
I --> K;
K -->|"T"| L;
K -->|"F"| M;
M -->|"T"| N;
N -->|"T"| O;
L --> J;
O --> J;
N -->|"F"| J;
M -->|"F"| J;
```

## `_get_loop`

```mermaid
flowchart TD;
A("Begin: _get_loop");
B("End: _get_loop");
F{"except AttributeError ?"};
G("return: fut._loop");
subgraph "Begin: try"
C[/"Begin: try"\];
D[\"End: try"/];
E["get_loop = fut.get_loop"];
end
D --> F;
F -->|"T"| G;
F -->|"F"| G;
G --> B;
A --> C;
C --> E;
E --> D;
```

## `_convert_future_exc`

```mermaid
flowchart TD;
A("Begin: _convert_future_exc");
B("End: _convert_future_exc");
C["exc_class = type(exc)"];
D{"if: exc_class is concurrent.futures.CancelledError ?"};
E("return: asyncio.CancelledError(*exc.args)");
F{"if: exc_class is concurrent.futures.TimeoutError ?"};
G("return: asyncio.TimeoutError(*exc.args)");
H{"if: exc_class is concurrent.futures.InvalidStateError ?"};
I("return: asyncio.InvalidStateError(*exc.args)");
J("return: exc");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
H -->|"F"| J;
E --> B;
G --> B;
I --> B;
J --> B;
```

## `_set_concurrent_future_state`

```mermaid
flowchart TD;
A("Begin: _set_concurrent_future_state");
B("End: _set_concurrent_future_state");
C["'Copy state from a future to a concurrent.futures.Future.'"];
D{"if: source.cancelled() ?"};
E["concurrent.cancel()"];
F{"if: not concurrent.set_running_or_notify_cancel() ?"};
G("return: ");
H["exception = source.exception()"];
I{"if: exception is not None ?"};
J["concurrent.set_exception(_convert_future_exc(exception))"];
K["result = source.result()"];
L["concurrent.set_result(result)"];
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H --> I;
I -->|"T"| J;
I -->|"F"| K;
K --> L;
J --> B;
L --> B;
```

## `_copy_future_state`

```mermaid
flowchart TD;
A("Begin: _copy_future_state");
B("End: _copy_future_state");
C["'Internal helper to copy state from another Future.\n\n    The other Future may be a concurrent.futures.Future.\n    '"];
D{"if: dest.done() ?"};
E("return: ");
F{"if: dest.cancelled() ?"};
G("return: ");
H{"if: source.cancelled() ?"};
I["dest.cancel()"];
J["exception = source.exception()"];
K{"if: exception is not None ?"};
L["dest.set_exception(_convert_future_exc(exception))"];
M["result = source.result()"];
N["dest.set_result(result)"];
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
H -->|"F"| J;
J --> K;
K -->|"T"| L;
K -->|"F"| M;
M --> N;
I --> B;
L --> B;
N --> B;
```

## `_chain_future`

```mermaid
flowchart TD;
A("Begin: _chain_future");
B("End: _chain_future");
C["'Chain two futures so that when one completes, so does the other.\n\n    The result (or exception) of source will be copied to destination.\n    If destination is cancelled, source gets cancelled too.\n    Compatible with both asyncio.Future and concurrent.futures.Future.\n    '"];
D{"if: not asyncio.isfuture(source) and not isinstance(source, concurrent.futures.Future) ?"};
E("raise TypeError('A future is required for source argument')");
F{"if: not asyncio.isfuture(destination) and not isinstance(destination, concurrent.futures.Future) ?"};
G("raise TypeError('A future is required for destination argument')");
H["source_loop = _get_loop(source) if asyncio.isfuture(source) else None"];
I["dest_loop = _get_loop(destination) if asyncio.isfuture(destination) else None"];
J{"if: asyncio.isfuture(future) ?"};
K["_copy_future_state(other, future)"];
L["_set_concurrent_future_state(future, other)"];
M{"if: destination.cancelled() ?"};
N{"if: source_loop is None or source_loop is dest_loop ?"};
O["source.cancel()"];
P["source_loop.call_soon_threadsafe(source.cancel)"];
Q{"if: destination.cancelled() and dest_loop is not None and dest_loop.is_closed() ?"};
R("return: ");
S{"if: dest_loop is None or dest_loop is source_loop ?"};
T["_set_state(destination, source)"];
U{"if: dest_loop.is_closed() ?"};
V("return: ");
W["dest_loop.call_soon_threadsafe(_set_state, destination, source)"];
X["destination.add_done_callback(_call_check_cancel)"];
Y["source.add_done_callback(_call_set_state)"];
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H --> I;
I --> J;
J -->|"T"| K;
J -->|"F"| L;
K --> M;
L --> M;
M -->|"T"| N;
N -->|"T"| O;
N -->|"F"| P;
O --> Q;
P --> Q;
M -->|"F"| Q;
Q -->|"T"| R;
Q -->|"F"| S;
S -->|"T"| T;
S -->|"F"| U;
U -->|"T"| V;
U -->|"F"| W;
T --> X;
W --> X;
X --> Y;
Y --> B;
```

## `_chain_future._set_state`

```mermaid
flowchart TD;
A("Begin: _chain_future._set_state");
B("End: _chain_future._set_state");
C{"if: asyncio.isfuture(future) ?"};
D["_copy_future_state(other, future)"];
E["_set_concurrent_future_state(future, other)"];
A --> C;
C -->|"T"| D;
C -->|"F"| E;
D --> B;
E --> B;
```

## `_chain_future._call_check_cancel`

```mermaid
flowchart TD;
A("Begin: _chain_future._call_check_cancel");
B("End: _chain_future._call_check_cancel");
C{"if: destination.cancelled() ?"};
D{"if: source_loop is None or source_loop is dest_loop ?"};
E["source.cancel()"];
F["source_loop.call_soon_threadsafe(source.cancel)"];
A --> C;
C -->|"T"| D;
D -->|"T"| E;
D -->|"F"| F;
E --> B;
F --> B;
C -->|"F"| B;
```

## `_chain_future._call_set_state`

```mermaid
flowchart TD;
A("Begin: _chain_future._call_set_state");
B("End: _chain_future._call_set_state");
C{"if: destination.cancelled() and dest_loop is not None and dest_loop.is_closed() ?"};
D("return: ");
E{"if: dest_loop is None or dest_loop is source_loop ?"};
F["_set_state(destination, source)"];
G{"if: dest_loop.is_closed() ?"};
H("return: ");
I["dest_loop.call_soon_threadsafe(_set_state, destination, source)"];
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
G -->|"F"| I;
F --> B;
I --> B;
```

## `chain_future`

```mermaid
flowchart TD;
A("Begin: chain_future");
B("End: chain_future");
G{"except (SystemExit, KeyboardInterrupt) ?"};
H("raise ");
I{"except BaseException as exc ?"};
J{"if: isinstance(destination, concurrent.futures.Future) ?"};
K{"if: destination.set_running_or_notify_cancel() ?"};
L["destination.set_exception(exc)"];
M["destination.set_exception(exc)"];
N("raise ");
subgraph "Begin: try"
C[/"Begin: try"\];
D[\"End: try"/];
E["_chain_future(source, destination)"];
F("return: destination");
end
D --> G;
G -->|"T"| H;
G -->|"F"| I;
I -->|"T"| J;
J -->|"T"| K;
K -->|"T"| L;
J -->|"F"| M;
L --> N;
K -->|"F"| N;
M --> N;
H --> B;
N --> B;
I -->|"F"| B;
A --> C;
C --> E;
E --> F;
F --> D;
```

## `_ensure_future`

```mermaid
flowchart TD;
A("Begin: _ensure_future");
B("End: _ensure_future");
C["called_wrap_awaitable = False"];
D{"if: not asyncio.iscoroutine(coro_or_future) ?"};
E{"if: inspect.isawaitable(coro_or_future) ?"};
F["coro_or_future = cast(Coroutine[None, None, T], _wrap_awaitable(coro_or_future))"];
G["called_wrap_awaitable = True"];
H("raise TypeError(f'An asyncio.Future, a coroutine or an awaitable is required. Got {type(coro_or_future).__name__} instead.')");
N{"except RuntimeError ?"};
O{"if: not called_wrap_awaitable ?"};
P["coro_or_future.close()"];
Q("raise ");
subgraph "Begin: try"
I[/"Begin: try"\];
J[\"End: try"/];
K{"if: CONTEXT_NOT_SUPPORTED ?"};
L("return: loop.create_task(coro_or_future, name=name)");
M("return: loop.create_task(coro_or_future, name=name, context=context)");
end
A --> C;
C --> D;
D -->|"T"| E;
E -->|"T"| F;
F --> G;
E -->|"F"| H;
J --> N;
N -->|"T"| O;
O -->|"T"| P;
P --> Q;
O -->|"F"| Q;
Q --> B;
N -->|"F"| B;
G --> I;
D -->|"F"| I;
I --> K;
K -->|"T"| L;
K -->|"F"| M;
L --> J;
M --> J;
```

## `_wrap_awaitable`

```mermaid
flowchart TD;
A("Begin: _wrap_awaitable");
B("End: _wrap_awaitable");
C["'Helper for asyncio.ensure_future().\n\n    Wraps awaitable (an object with __await__) into a coroutine\n    that will later be wrapped in a Task by ensure_future().\n    '"];
D("return: (yield from awaitable.__await__())");
A --> C;
C --> D;
D --> B;
```

## `run_coroutine_threadsafe`

```mermaid
flowchart TD;
A("Begin: run_coroutine_threadsafe");
B("End: run_coroutine_threadsafe");
C["'Submit a coroutine object to a given event loop.\n\n    Return a asyncio.Future to access the result.\n    '"];
D["future: asyncio.Future[T] = asyncio.Future(loop=loop)"];
H{"except (SystemExit, KeyboardInterrupt) ?"};
I("raise ");
J{"except BaseException as exc ?"};
K["future.set_exception(exc)"];
L("raise ");
M["loop.call_soon_threadsafe(callback, context=context)"];
N("return: future");
subgraph "Begin: try"
E[/"Begin: try"\];
F[\"End: try"/];
G["chain_future(_ensure_future(coro, loop=loop, name=name, context=context), future)"];
end
A --> C;
C --> D;
F --> H;
H -->|"T"| I;
H -->|"F"| J;
J -->|"T"| K;
K --> L;
J -->|"F"| M;
M --> N;
N --> B;
D --> E;
E --> G;
G --> F;
```

## `run_coroutine_threadsafe.callback`

```mermaid
flowchart TD;
A("Begin: run_coroutine_threadsafe.callback");
B("End: run_coroutine_threadsafe.callback");
F{"except (SystemExit, KeyboardInterrupt) ?"};
G("raise ");
H{"except BaseException as exc ?"};
I["future.set_exception(exc)"];
J("raise ");
subgraph "Begin: try"
C[/"Begin: try"\];
D[\"End: try"/];
E["chain_future(_ensure_future(coro, loop=loop, name=name, context=context), future)"];
end
D --> F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
I --> J;
G --> B;
J --> B;
H -->|"F"| B;
A --> C;
C --> E;
E --> D;
```

## `recast_checkpoint_ns`

```mermaid
flowchart TD;
A("Begin: recast_checkpoint_ns");
B("End: recast_checkpoint_ns");
C["'Remove task IDs from checkpoint namespace.\n\n    Args:\n        ns (str): The checkpoint namespace with task IDs.\n\n    Returns:\n        str: The checkpoint namespace without task IDs.\n    '"];
D("return: NS_SEP.join(part.split(NS_END)[0] for part in ns.split(NS_SEP) if not part.isdigit())");
A --> C;
C --> D;
D --> B;
```

## `patch_configurable`

```mermaid
flowchart TD;
A("Begin: patch_configurable");
B("End: patch_configurable");
C{"if: config is None ?"};
D("return: {CONF: patch}");
E{"if: CONF not in config ?"};
F("return: {**config, CONF: patch}");
G("return: {**config, CONF: {**config[CONF], **patch}}");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
D --> B;
F --> B;
G --> B;
```

## `patch_checkpoint_map`

```mermaid
flowchart TD;
A("Begin: patch_checkpoint_map");
B("End: patch_checkpoint_map");
C{"if: config is None ?"};
D("return: config");
E{"if: (parents := (metadata.get('parents') if metadata else None)) ?"};
F["conf = config[CONF]"];
G("return: patch_configurable(config, {CONFIG_KEY_CHECKPOINT_MAP: {**parents, conf[CONFIG_KEY_CHECKPOINT_NS]: conf[CONFIG_KEY_CHECKPOINT_ID]}})");
H("return: config");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
F --> G;
E -->|"F"| H;
D --> B;
G --> B;
H --> B;
```

## `merge_configs`

```mermaid
flowchart TD;
A("Begin: merge_configs");
B("End: merge_configs");
C["'Merge multiple configs into one.\n\n    Args:\n        *configs (Optional[RunnableConfig]): The configs to merge.\n\n    Returns:\n        RunnableConfig: The merged config.\n    '"];
D["base: RunnableConfig = {}"];
AZ{"if: CONF not in base ?"};
BA["base[CONF] = {}"];
BB("return: base");
subgraph "Begin: for config in configs"
E[/"Begin: for config in configs"\];
F[\"End: for config in configs"/];
G{"if: config is None ?"};
H["continue"];
subgraph "Begin: for (key, value) in config.items()"
I[/"Begin: for (key, value) in config.items()"\];
J[\"End: for (key, value) in config.items()"/];
K{"if: not value ?"};
L["continue"];
M{"if: key == 'metadata' ?"};
N{"if: (base_value := base.get(key)) ?"};
O["base[key] = {**base_value, **value}"];
P["base[key] = value"];
Q{"if: key == 'tags' ?"};
R{"if: (base_value := base.get(key)) ?"};
S["base[key] = [*base_value, *value]"];
T["base[key] = value"];
U{"if: key == CONF ?"};
V{"if: (base_value := base.get(key)) ?"};
W["base[key] = {**base_value, **value}"];
X["base[key] = value"];
Y{"if: key == 'callbacks' ?"};
Z["base_callbacks = base.get('callbacks')"];
AA{"if: isinstance(value, list) ?"};
AB{"if: base_callbacks is None ?"};
AC["base['callbacks'] = value.copy()"];
AD{"if: isinstance(base_callbacks, list) ?"};
AE["base['callbacks'] = base_callbacks + value"];
AF["mngr = base_callbacks.copy()"];
AJ["base['callbacks'] = mngr"];
AK{"if: isinstance(value, BaseCallbackManager) ?"};
AL{"if: base_callbacks is None ?"};
AM["base['callbacks'] = value.copy()"];
AN{"if: isinstance(base_callbacks, list) ?"};
AO["mngr = value.copy()"];
AS["base['callbacks'] = mngr"];
AT["base['callbacks'] = base_callbacks.merge(value)"];
AU("raise NotImplementedError");
AV{"if: key == 'recursion_limit' ?"};
AW{"if: config['recursion_limit'] != DEFAULT_RECURSION_LIMIT ?"};
AX["base['recursion_limit'] = config['recursion_limit']"];
AY["base[key] = config[key]"];
subgraph "Begin: for callback in value"
AG[/"Begin: for callback in value"\];
AH[\"End: for callback in value"/];
AI["mngr.add_handler(callback, inherit=True)"];
end
subgraph "Begin: for callback in base_callbacks"
AP[/"Begin: for callback in base_callbacks"\];
AQ[\"End: for callback in base_callbacks"/];
AR["mngr.add_handler(callback, inherit=True)"];
end
end
end
A --> C;
C --> D;
F --> AZ;
AZ -->|"T"| BA;
BA --> BB;
AZ -->|"F"| BB;
BB --> B;
D --> E;
E --> G;
G -->|"T"| H;
H --> E;
J --> F;
G -->|"F"| I;
I --> K;
K -->|"T"| L;
L --> I;
K -->|"F"| M;
M -->|"T"| N;
N -->|"T"| O;
N -->|"F"| P;
M -->|"F"| Q;
Q -->|"T"| R;
R -->|"T"| S;
R -->|"F"| T;
Q -->|"F"| U;
U -->|"T"| V;
V -->|"T"| W;
V -->|"F"| X;
U -->|"F"| Y;
Y -->|"T"| Z;
Z --> AA;
AA -->|"T"| AB;
AB -->|"T"| AC;
AB -->|"F"| AD;
AD -->|"T"| AE;
AD -->|"F"| AF;
AH --> AJ;
AA -->|"F"| AK;
AK -->|"T"| AL;
AL -->|"T"| AM;
AL -->|"F"| AN;
AN -->|"T"| AO;
AQ --> AS;
AN -->|"F"| AT;
AK -->|"F"| AU;
Y -->|"F"| AV;
AV -->|"T"| AW;
AW -->|"T"| AX;
AV -->|"F"| AY;
O --> J;
P --> J;
S --> J;
T --> J;
W --> J;
X --> J;
AC --> J;
AE --> J;
AJ --> J;
AM --> J;
AS --> J;
AT --> J;
AU --> J;
AX --> J;
AW -->|"F"| J;
AY --> J;
AF --> AG;
AG --> AI;
AI --> AH;
AO --> AP;
AP --> AR;
AR --> AQ;
```

## `patch_config`

```mermaid
flowchart TD;
A("Begin: patch_config");
B("End: patch_config");
C["'Patch a config with new values.\n\n    Args:\n        config (Optional[RunnableConfig]): The config to patch.\n        callbacks (Optional[BaseCallbackManager], optional): The callbacks to set.\n          Defaults to None.\n        recursion_limit (Optional[int], optional): The recursion limit to set.\n          Defaults to None.\n        max_concurrency (Optional[int], optional): The max concurrency to set.\n          Defaults to None.\n        run_name (Optional[str], optional): The run name to set. Defaults to None.\n        configurable (Optional[Dict[str, Any]], optional): The configurable to set.\n          Defaults to None.\n\n    Returns:\n        RunnableConfig: The patched config.\n    '"];
D["config = config.copy() if config is not None else {}"];
E{"if: callbacks is not None ?"};
F["config['callbacks'] = callbacks"];
G{"if: 'run_name' in config ?"};
H["delete: config['run_name']"];
I{"if: 'run_id' in config ?"};
J["delete: config['run_id']"];
K{"if: recursion_limit is not None ?"};
L["config['recursion_limit'] = recursion_limit"];
M{"if: max_concurrency is not None ?"};
N["config['max_concurrency'] = max_concurrency"];
O{"if: run_name is not None ?"};
P["config['run_name'] = run_name"];
Q{"if: configurable is not None ?"};
R["config[CONF] = {**config.get(CONF, {}), **configurable}"];
S("return: config");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
G -->|"T"| H;
H --> I;
G -->|"F"| I;
I -->|"T"| J;
J --> K;
I -->|"F"| K;
E -->|"F"| K;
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
S --> B;
```

## `get_callback_manager_for_config`

```mermaid
flowchart TD;
A("Begin: get_callback_manager_for_config");
B("End: get_callback_manager_for_config");
C["'Get a callback manager for a config.\n\n    Args:\n        config (RunnableConfig): The config.\n\n    Returns:\n        CallbackManager: The callback manager.\n    '"];
D["all_tags = config.get('tags')"];
E{"if: all_tags is not None and tags is not None ?"};
F["all_tags = [*all_tags, *tags]"];
G{"if: tags is not None ?"};
H["all_tags = list(tags)"];
I{"if: (callbacks := config.get('callbacks')) and isinstance(callbacks, CallbackManager) ?"};
J{"if: all_tags ?"};
K["callbacks.add_tags(all_tags)"];
L{"if: (metadata := config.get('metadata')) ?"};
M["callbacks.add_metadata(metadata)"];
N("return: callbacks");
O("return: CallbackManager.configure(inheritable_callbacks=config.get('callbacks'), inheritable_tags=all_tags, inheritable_metadata=config.get('metadata'))");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
F --> I;
H --> I;
G -->|"F"| I;
I -->|"T"| J;
J -->|"T"| K;
K --> L;
J -->|"F"| L;
L -->|"T"| M;
M --> N;
L -->|"F"| N;
I -->|"F"| O;
N --> B;
O --> B;
```

## `get_async_callback_manager_for_config`

```mermaid
flowchart TD;
A("Begin: get_async_callback_manager_for_config");
B("End: get_async_callback_manager_for_config");
C["'Get an async callback manager for a config.\n\n    Args:\n        config (RunnableConfig): The config.\n\n    Returns:\n        AsyncCallbackManager: The async callback manager.\n    '"];
D["all_tags = config.get('tags')"];
E{"if: all_tags is not None and tags is not None ?"};
F["all_tags = [*all_tags, *tags]"];
G{"if: tags is not None ?"};
H["all_tags = list(tags)"];
I{"if: (callbacks := config.get('callbacks')) and isinstance(callbacks, AsyncCallbackManager) ?"};
J{"if: all_tags ?"};
K["callbacks.add_tags(all_tags)"];
L{"if: (metadata := config.get('metadata')) ?"};
M["callbacks.add_metadata(metadata)"];
N("return: callbacks");
O("return: AsyncCallbackManager.configure(inheritable_callbacks=config.get('callbacks'), inheritable_tags=config.get('tags'), inheritable_metadata=config.get('metadata'))");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
F --> I;
H --> I;
G -->|"F"| I;
I -->|"T"| J;
J -->|"T"| K;
K --> L;
J -->|"F"| L;
L -->|"T"| M;
M --> N;
L -->|"F"| N;
I -->|"F"| O;
N --> B;
O --> B;
```

## `_is_not_empty`

```mermaid
flowchart TD;
A("Begin: _is_not_empty");
B("End: _is_not_empty");
C{"if: isinstance(value, (list, tuple, dict)) ?"};
D("return: len(value) > 0");
E("return: value is not None");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
D --> B;
E --> B;
```

## `ensure_config`

```mermaid
flowchart TD;
A("Begin: ensure_config");
B("End: ensure_config");
C["'Ensure that a config is a dict with all keys present.\n\n    Args:\n        config (Optional[RunnableConfig], optional): The config to ensure.\n          Defaults to None.\n\n    Returns:\n        RunnableConfig: The ensured config.\n    '"];
D["empty = RunnableConfig(tags=[], metadata=ChainMap(), callbacks=None, recursion_limit=DEFAULT_RECURSION_LIMIT, configurable={})"];
E{"if: (var_config := var_child_runnable_config.get()) ?"};
F["empty.update({k: v.copy() if k in COPIABLE_KEYS else v for k, v in var_config.items() if _is_not_empty(v)})"];
Y("return: empty");
subgraph "Begin: for config in configs"
G[/"Begin: for config in configs"\];
H[\"End: for config in configs"/];
I{"if: config is None ?"};
J["continue"];
subgraph "Begin: for (k, v) in config.items()"
K[/"Begin: for (k, v) in config.items()"\];
L[\"End: for (k, v) in config.items()"/];
M{"if: _is_not_empty(v) and k in CONFIG_KEYS ?"};
N{"if: k == CONF ?"};
O["empty[k] = cast(dict, v).copy()"];
P["empty[k] = v"];
end
subgraph "Begin: for (k, v) in config.items()"
Q[/"Begin: for (k, v) in config.items()"\];
R[\"End: for (k, v) in config.items()"/];
S{"if: _is_not_empty(v) and k not in CONFIG_KEYS ?"};
T["empty[CONF][k] = v"];
end
end
subgraph "Begin: for (key, value) in empty[CONF].items()"
U[/"Begin: for (key, value) in empty[CONF].items()"\];
V[\"End: for (key, value) in empty[CONF].items()"/];
W{"if: not key.startswith('__') and isinstance(value, (str, int, float, bool)) and key not in empty['metadata'] ?"};
X["empty['metadata'][key] = value"];
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
V --> Y;
Y --> B;
F --> G;
E -->|"F"| G;
G --> I;
I -->|"T"| J;
J --> G;
R --> H;
I -->|"F"| K;
K --> M;
M -->|"T"| N;
N -->|"T"| O;
N -->|"F"| P;
O --> L;
P --> L;
M -->|"F"| L;
L --> Q;
Q --> S;
S -->|"T"| T;
T --> R;
S -->|"F"| R;
H --> U;
U --> W;
W -->|"T"| X;
X --> V;
W -->|"F"| V;
```

## `_set_config_context`

```mermaid
flowchart TD;
A("Begin: _set_config_context");
B("End: _set_config_context");
C["'Set the child Runnable config + tracing context.\n\n    Args:\n        config (RunnableConfig): The config to set.\n    '"];
D["config_token = var_child_runnable_config.set(config)"];
E["current_context = None"];
F{"if: (callbacks := config.get('callbacks')) and (parent_run_id := getattr(callbacks, 'parent_run_id', None)) and (tracer := next((handler for handler in getattr(callbacks, 'handlers', []) if isinstance(handler, LangChainTracer)), None)) and (run := tracer.run_map.get(str(parent_run_id))) ?"};
G["current_context = get_tracing_context()"];
H["_set_tracing_context({'parent': run})"];
I("return: (config_token, current_context)");
A --> C;
C --> D;
D --> E;
E --> F;
F -->|"T"| G;
G --> H;
H --> I;
F -->|"F"| I;
I --> B;
```

## `set_config_context`

```mermaid
flowchart TD;
A("Begin: set_config_context");
B("End: set_config_context");
C["'Set the child Runnable config + tracing context.\n\n    Args:\n        config (RunnableConfig): The config to set.\n    '"];
D["ctx = copy_context()"];
E["(config_token, _) = ctx.run(_set_config_context, config)"];
subgraph "Begin: try"
F[/"Begin: try"\];
G[\"End: try"/];
H["(yield ctx)"];
end
A --> C;
C --> D;
D --> E;
G --> B;
E --> F;
F --> H;
H --> G;
```

## `_RunnableWithWriter.__call__`

```mermaid
flowchart TD;
A("Begin: _RunnableWithWriter.__call__");
B("End: _RunnableWithWriter.__call__");
C["..."];
A --> C;
C --> B;
```

## `_RunnableWithStore.__call__`

```mermaid
flowchart TD;
A("Begin: _RunnableWithStore.__call__");
B("End: _RunnableWithStore.__call__");
C["..."];
A --> C;
C --> B;
```

## `_RunnableWithWriterStore.__call__`

```mermaid
flowchart TD;
A("Begin: _RunnableWithWriterStore.__call__");
B("End: _RunnableWithWriterStore.__call__");
C["..."];
A --> C;
C --> B;
```

## `_RunnableWithConfigWriter.__call__`

```mermaid
flowchart TD;
A("Begin: _RunnableWithConfigWriter.__call__");
B("End: _RunnableWithConfigWriter.__call__");
C["..."];
A --> C;
C --> B;
```

## `_RunnableWithConfigStore.__call__`

```mermaid
flowchart TD;
A("Begin: _RunnableWithConfigStore.__call__");
B("End: _RunnableWithConfigStore.__call__");
C["..."];
A --> C;
C --> B;
```

## `_RunnableWithConfigWriterStore.__call__`

```mermaid
flowchart TD;
A("Begin: _RunnableWithConfigWriterStore.__call__");
B("End: _RunnableWithConfigWriterStore.__call__");
C["..."];
A --> C;
C --> B;
```

## `RunnableCallable.__init__`

```mermaid
flowchart TD;
A("Begin: RunnableCallable.__init__");
B("End: RunnableCallable.__init__");
C["self.name = name"];
D{"if: self.name is None ?"};
E{"if: func ?"};
J{"except AttributeError ?"};
K{"if: afunc ?"};
O{"except AttributeError ?"};
P["self.func = func"];
Q["self.afunc = afunc"];
R["self.tags = tags"];
S["self.kwargs = kwargs"];
T["self.trace = trace"];
U["self.recurse = recurse"];
V["self.explode_args = explode_args"];
W{"if: func is None and afunc is None ?"};
X("raise ValueError('At least one of func or afunc must be provided.')");
Y{"if: func_accepts_config is not None ?"};
Z["self.func_accepts_config = func_accepts_config"];
AA["self.func_accepts: dict[str, Tuple[str, Any]] = {}"];
AB["params = inspect.signature(cast(Callable, func or afunc)).parameters"];
AC["self.func_accepts_config = 'config' in params"];
AD["self.func_accepts = {}"];
subgraph "Begin: try"
F[/"Begin: try"\];
G[\"End: try"/];
H{"if: func.__name__ != '<lambda>' ?"};
I["self.name = func.__name__"];
end
subgraph "Begin: try"
L[/"Begin: try"\];
M[\"End: try"/];
N["self.name = afunc.__name__"];
end
subgraph "Begin: for (kw, typ, config_key, default) in KWARGS_CONFIG_KEYS"
AE[/"Begin: for (kw, typ, config_key, default) in KWARGS_CONFIG_KEYS"\];
AF[\"End: for (kw, typ, config_key, default) in KWARGS_CONFIG_KEYS"/];
AG["p = params.get(kw)"];
AH{"if: p is None or p.kind not in VALID_KINDS ?"};
AI["continue"];
AJ{"if: typ != (ANY_TYPE,) and p.annotation not in typ ?"};
AK["continue"];
AL["self.func_accepts[kw] = (config_key, default)"];
end
A --> C;
C --> D;
D -->|"T"| E;
G --> J;
E -->|"F"| K;
M --> O;
J -->|"T"| P;
J -->|"F"| P;
O -->|"T"| P;
O -->|"F"| P;
K -->|"F"| P;
D -->|"F"| P;
P --> Q;
Q --> R;
R --> S;
S --> T;
T --> U;
U --> V;
V --> W;
W -->|"T"| X;
W -->|"F"| Y;
Y -->|"T"| Z;
Z --> AA;
Y -->|"F"| AB;
AB --> AC;
AC --> AD;
AA --> B;
AF --> B;
E -->|"T"| F;
F --> H;
H -->|"T"| I;
I --> G;
H -->|"F"| G;
K -->|"T"| L;
L --> N;
N --> M;
AD --> AE;
AE --> AG;
AG --> AH;
AH -->|"T"| AI;
AI --> AE;
AH -->|"F"| AJ;
AJ -->|"T"| AK;
AK --> AE;
AJ -->|"F"| AL;
AL --> AF;
```

## `RunnableCallable.__repr__`

```mermaid
flowchart TD;
A("Begin: RunnableCallable.__repr__");
B("End: RunnableCallable.__repr__");
C["repr_args = {k: v for k, v in self.__dict__.items() if k not in {'name', 'func', 'afunc', 'config', 'kwargs', 'trace'}}"];
D("return: f"{self.get_name()}({', '.join(f'{k}={v!r}' for k, v in repr_args.items())})"");
A --> C;
C --> D;
D --> B;
```

## `RunnableCallable.invoke`

```mermaid
flowchart TD;
A("Begin: RunnableCallable.invoke");
B("End: RunnableCallable.invoke");
C{"if: self.func is None ?"};
D("raise TypeError(f'No synchronous function provided to "{self.name}".\nEither initialize with a synchronous function or invoke via the async API (ainvoke, astream, etc.)')");
E{"if: config is None ?"};
F["config = ensure_config()"];
G{"if: self.explode_args ?"};
H["(args, _kwargs) = input"];
I["kwargs = {**self.kwargs, **_kwargs, **kwargs}"];
J["args = (input,)"];
K["kwargs = {**self.kwargs, **kwargs}"];
L{"if: self.func_accepts_config ?"};
M["kwargs['config'] = config"];
N["_conf = config[CONF]"];
V{"if: self.trace ?"};
W["callback_manager = get_callback_manager_for_config(config, self.tags)"];
X["run_manager = callback_manager.on_chain_start(None, input, name=config.get('run_name') or self.get_name(), run_id=config.pop('run_id', None))"];
AE{"except BaseException as e ?"};
AF["run_manager.on_chain_error(e)"];
AG("raise ");
AK{"if: isinstance(ret, Runnable) and self.recurse ?"};
AL("return: ret.invoke(input, config)");
AM("return: ret");
subgraph "Begin: for (kw, (config_key, default_value)) in self.func_accepts.items()"
O[/"Begin: for (kw, (config_key, default_value)) in self.func_accepts.items()"\];
P[\"End: for (kw, (config_key, default_value)) in self.func_accepts.items()"/];
Q{"if: kw in kwargs ?"};
R["continue"];
S{"if: config_key not in _conf and default_value is inspect.Parameter.empty ?"};
T("raise ValueError(f"Missing required config key '{config_key}' for '{self.name}'.")");
U["kwargs[kw] = _conf.get(config_key, default_value)"];
end
subgraph "Begin: try"
Y[/"Begin: try"\];
Z[\"End: try"/];
AA["child_config = patch_config(config, callbacks=run_manager.get_child())"];
subgraph "Begin: with set_config_context(child_config)"
AB[/"Begin: with set_config_context(child_config)"\];
AC[\"End: with set_config_context(child_config)"/];
AD["ret = context.run(self.func, *args, **kwargs)"];
end
end
subgraph "Begin: with set_config_context(config)"
AH[/"Begin: with set_config_context(config)"\];
AI[\"End: with set_config_context(config)"/];
AJ["ret = context.run(self.func, *args, **kwargs)"];
end
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
F --> G;
E -->|"F"| G;
G -->|"T"| H;
H --> I;
G -->|"F"| J;
J --> K;
I --> L;
K --> L;
L -->|"T"| M;
M --> N;
L -->|"F"| N;
P --> V;
V -->|"T"| W;
W --> X;
Z --> AE;
AE -->|"T"| AF;
AF --> AG;
AE -->|"F"| AK;
AI --> AK;
AK -->|"T"| AL;
AK -->|"F"| AM;
AM --> B;
N --> O;
O --> Q;
Q -->|"T"| R;
R --> O;
Q -->|"F"| S;
S -->|"T"| T;
S -->|"F"| U;
U --> P;
X --> Y;
Y --> AA;
AC --> Z;
AA --> AB;
AB --> AD;
AD --> AC;
V -->|"F"| AH;
AH --> AJ;
AJ --> AI;
```

## `is_async_callable`

```mermaid
flowchart TD;
A("Begin: is_async_callable");
B("End: is_async_callable");
C["'Check if a function is async.'"];
D("return: asyncio.iscoroutinefunction(func) or hasattr(func, '__call__') and asyncio.iscoroutinefunction(func.__call__)");
A --> C;
C --> D;
D --> B;
```

## `is_async_generator`

```mermaid
flowchart TD;
A("Begin: is_async_generator");
B("End: is_async_generator");
C["'Check if a function is an async generator.'"];
D("return: inspect.isasyncgenfunction(func) or hasattr(func, '__call__') and inspect.isasyncgenfunction(func.__call__)");
A --> C;
C --> D;
D --> B;
```

## `coerce_to_runnable`

```mermaid
flowchart TD;
A("Begin: coerce_to_runnable");
B("End: coerce_to_runnable");
C["'Coerce a runnable-like object into a Runnable.\n\n    Args:\n        thing: A runnable-like object.\n\n    Returns:\n        A Runnable.\n    '"];
D{"if: isinstance(thing, Runnable) ?"};
E("return: thing");
F{"if: is_async_generator(thing) or inspect.isgeneratorfunction(thing) ?"};
G("return: RunnableLambda(thing, name=name)");
H{"if: callable(thing) ?"};
I{"if: is_async_callable(thing) ?"};
J("return: RunnableCallable(None, thing, name=name, trace=trace)");
K("return: RunnableCallable(thing, wraps(thing)(partial(run_in_executor, None, thing)), name=name, trace=trace)");
L{"if: isinstance(thing, dict) ?"};
M("return: RunnableParallel(thing)");
N("raise TypeError(f'Expected a Runnable, callable or dict.Instead got an unsupported type: {type(thing)}')");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
I -->|"T"| J;
I -->|"F"| K;
H -->|"F"| L;
L -->|"T"| M;
L -->|"F"| N;
E --> B;
G --> B;
J --> B;
K --> B;
M --> B;
N --> B;
```

## `RunnableSeq.__init__`

```mermaid
flowchart TD;
A("Begin: RunnableSeq.__init__");
B("End: RunnableSeq.__init__");
C["'Create a new RunnableSeq.\n\n        Args:\n            steps: The steps to include in the sequence.\n            name: The name of the Runnable. Defaults to None.\n\n        Raises:\n            ValueError: If the sequence has less than 2 steps.\n        '"];
D["steps_flat: list[Runnable] = []"];
L{"if: len(steps_flat) < 2 ?"};
M("raise ValueError(f'RunnableSeq must have at least 2 steps, got {len(steps_flat)}')");
N["self.steps = steps_flat"];
O["self.name = name"];
P["self.trace_inputs = trace_inputs"];
subgraph "Begin: for step in steps"
E[/"Begin: for step in steps"\];
F[\"End: for step in steps"/];
G{"if: isinstance(step, RunnableSequence) ?"};
H["steps_flat.extend(step.steps)"];
I{"if: isinstance(step, RunnableSeq) ?"};
J["steps_flat.extend(step.steps)"];
K["steps_flat.append(coerce_to_runnable(step, name=None, trace=True))"];
end
A --> C;
C --> D;
F --> L;
L -->|"T"| M;
L -->|"F"| N;
N --> O;
O --> P;
P --> B;
D --> E;
E --> G;
G -->|"T"| H;
G -->|"F"| I;
I -->|"T"| J;
I -->|"F"| K;
H --> F;
J --> F;
K --> F;
```

## `RunnableSeq.__or__`

```mermaid
flowchart TD;
A("Begin: RunnableSeq.__or__");
B("End: RunnableSeq.__or__");
C{"if: isinstance(other, RunnableSequence) ?"};
D("return: RunnableSeq(*self.steps, other.first, *other.middle, other.last, name=self.name or other.name)");
E{"if: isinstance(other, RunnableSeq) ?"};
F("return: RunnableSeq(*self.steps, *other.steps, name=self.name or other.name)");
G("return: RunnableSeq(*self.steps, coerce_to_runnable(other, name=None, trace=True), name=self.name)");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
D --> B;
F --> B;
G --> B;
```

## `RunnableSeq.__ror__`

```mermaid
flowchart TD;
A("Begin: RunnableSeq.__ror__");
B("End: RunnableSeq.__ror__");
C{"if: isinstance(other, RunnableSequence) ?"};
D("return: RunnableSequence(other.first, *other.middle, other.last, *self.steps, name=other.name or self.name)");
E{"if: isinstance(other, RunnableSeq) ?"};
F("return: RunnableSeq(*other.steps, *self.steps, name=other.name or self.name)");
G("return: RunnableSequence(coerce_to_runnable(other, name=None, trace=True), *self.steps, name=self.name)");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
D --> B;
F --> B;
G --> B;
```

## `RunnableSeq.invoke`

```mermaid
flowchart TD;
A("Begin: RunnableSeq.invoke");
B("End: RunnableSeq.invoke");
C{"if: config is None ?"};
D["config = ensure_config()"];
E["callback_manager = get_callback_manager_for_config(config)"];
F["run_manager = callback_manager.on_chain_start(None, self.trace_inputs(input) if self.trace_inputs is not None else input, name=config.get('run_name') or self.get_name(), run_id=config.pop('run_id', None))"];
O{"except BaseException as e ?"};
P["run_manager.on_chain_error(e)"];
Q("raise ");
subgraph "Begin: try"
G[/"Begin: try"\];
H[\"End: try"/];
subgraph "Begin: for (i, step) in enumerate(self.steps)"
I[/"Begin: for (i, step) in enumerate(self.steps)"\];
J[\"End: for (i, step) in enumerate(self.steps)"/];
K["config = patch_config(config, callbacks=run_manager.get_child(f'seq:step:{i + 1}'))"];
L{"if: i == 0 ?"};
M["input = step.invoke(input, config, **kwargs)"];
N["input = step.invoke(input, config)"];
end
end
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E --> F;
H --> O;
O -->|"T"| P;
P --> Q;
Q --> B;
O -->|"F"| B;
F --> G;
J --> H;
G --> I;
I --> K;
K --> L;
L -->|"T"| M;
L -->|"F"| N;
M --> J;
N --> J;
```

## `RunnableSeq.stream`

```mermaid
flowchart TD;
A("Begin: RunnableSeq.stream");
B("End: RunnableSeq.stream");
C{"if: config is None ?"};
D["config = ensure_config()"];
E["callback_manager = get_callback_manager_for_config(config)"];
F["run_manager = callback_manager.on_chain_start(None, self.trace_inputs(input) if self.trace_inputs is not None else input, name=config.get('run_name') or self.get_name(), run_id=config.pop('run_id', None))"];
AF{"except BaseException as e ?"};
AG["run_manager.on_chain_error(e)"];
AH("raise ");
subgraph "Begin: try"
G[/"Begin: try"\];
H[\"End: try"/];
O{"if: (stream_handler := next((cast(_StreamingCallbackHandler, h) for h in run_manager.handlers if isinstance(h, _StreamingCallbackHandler)), None)) ?"};
P["iterator = stream_handler.tap_output_iter(run_manager.run_id, iterator)"];
Q["output: Any = None"];
R["add_supported = False"];
subgraph "Begin: for (idx, step) in enumerate(self.steps)"
I[/"Begin: for (idx, step) in enumerate(self.steps)"\];
J[\"End: for (idx, step) in enumerate(self.steps)"/];
K["config = patch_config(config, callbacks=run_manager.get_child(f'seq:step:{idx + 1}'))"];
L{"if: idx == 0 ?"};
M["iterator = step.stream(input, config, **kwargs)"];
N["iterator = step.transform(iterator, config)"];
end
subgraph "Begin: for chunk in iterator"
S[/"Begin: for chunk in iterator"\];
T[\"End: for chunk in iterator"/];
U["(yield chunk)"];
V{"if: output is None ?"};
W["output = chunk"];
X{"if: add_supported ?"};
AB{"except TypeError ?"};
AC["output = chunk"];
AD["add_supported = False"];
AE["output = chunk"];
subgraph "Begin: try"
Y[/"Begin: try"\];
Z[\"End: try"/];
AA["output = output + chunk"];
end
end
end
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E --> F;
H --> AF;
AF -->|"T"| AG;
AG --> AH;
AH --> B;
AF -->|"F"| B;
F --> G;
J --> O;
O -->|"T"| P;
P --> Q;
O -->|"F"| Q;
Q --> R;
T --> H;
G --> I;
I --> K;
K --> L;
L -->|"T"| M;
L -->|"F"| N;
M --> J;
N --> J;
R --> S;
S --> U;
U --> V;
V -->|"T"| W;
V -->|"F"| X;
Z --> AB;
AB -->|"T"| AC;
AC --> AD;
X -->|"F"| AE;
W --> T;
AD --> T;
AB -->|"F"| T;
AE --> T;
X -->|"T"| Y;
Y --> AA;
AA --> Z;
```

## `deprecated`

```mermaid
flowchart TD;
A("Begin: deprecated");
B("End: deprecated");
C["removal_str = removal if removal else 'a future version'"];
D["message = f'{obj.__name__} is deprecated as of version {since} and will be removed in {removal_str}. Use {alternative} instead.{example}'"];
E{"if: isinstance(obj, type) ?"};
F["original_init = obj.__init__"];
G["warnings.warn(message, LangGraphDeprecationWarning, stacklevel=2)"];
H["original_init(self, *args, **kwargs)"];
I["obj.__init__ = new_init"];
J["docstring = f'**Deprecated**: This class is deprecated as of version {since}. Use `{alternative}` instead.'"];
K{"if: obj.__doc__ ?"};
L["docstring = docstring + f'\n\n{obj.__doc__}'"];
M["obj.__doc__ = docstring"];
N("return: cast(C, obj)");
O{"if: callable(obj) ?"};
P["warnings.warn(message, LangGraphDeprecationWarning, stacklevel=2)"];
Q("return: obj(*args, **kwargs)");
R["docstring = f'**Deprecated**: This function is deprecated as of version {since}. Use `{alternative}` instead.'"];
S{"if: obj.__doc__ ?"};
T["docstring = docstring + f'\n\n{obj.__doc__}'"];
U["wrapper.__doc__ = docstring"];
V("return: cast(F, wrapper)");
W("raise TypeError(f"Can only add deprecation decorator to classes or callables, got '{type(obj)}' instead.")");
X("return: decorator");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
G --> H;
H --> I;
I --> J;
J --> K;
K -->|"T"| L;
L --> M;
K -->|"F"| M;
M --> N;
E -->|"F"| O;
O -->|"T"| P;
P --> Q;
R --> S;
S -->|"T"| T;
T --> U;
S -->|"F"| U;
U --> V;
O -->|"F"| W;
X --> B;
```

## `deprecated.decorator`

```mermaid
flowchart TD;
A("Begin: deprecated.decorator");
B("End: deprecated.decorator");
C["removal_str = removal if removal else 'a future version'"];
D["message = f'{obj.__name__} is deprecated as of version {since} and will be removed in {removal_str}. Use {alternative} instead.{example}'"];
E{"if: isinstance(obj, type) ?"};
F["original_init = obj.__init__"];
G["warnings.warn(message, LangGraphDeprecationWarning, stacklevel=2)"];
H["original_init(self, *args, **kwargs)"];
I["obj.__init__ = new_init"];
J["docstring = f'**Deprecated**: This class is deprecated as of version {since}. Use `{alternative}` instead.'"];
K{"if: obj.__doc__ ?"};
L["docstring = docstring + f'\n\n{obj.__doc__}'"];
M["obj.__doc__ = docstring"];
N("return: cast(C, obj)");
O{"if: callable(obj) ?"};
P["warnings.warn(message, LangGraphDeprecationWarning, stacklevel=2)"];
Q("return: obj(*args, **kwargs)");
R["docstring = f'**Deprecated**: This function is deprecated as of version {since}. Use `{alternative}` instead.'"];
S{"if: obj.__doc__ ?"};
T["docstring = docstring + f'\n\n{obj.__doc__}'"];
U["wrapper.__doc__ = docstring"];
V("return: cast(F, wrapper)");
W("raise TypeError(f"Can only add deprecation decorator to classes or callables, got '{type(obj)}' instead.")");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
G --> H;
H --> I;
I --> J;
J --> K;
K -->|"T"| L;
L --> M;
K -->|"F"| M;
M --> N;
E -->|"F"| O;
O -->|"T"| P;
P --> Q;
R --> S;
S -->|"T"| T;
T --> U;
S -->|"F"| U;
U --> V;
O -->|"F"| W;
N --> B;
V --> B;
W --> B;
```

## `deprecated.decorator.new_init`

```mermaid
flowchart TD;
A("Begin: deprecated.decorator.new_init");
B("End: deprecated.decorator.new_init");
C["warnings.warn(message, LangGraphDeprecationWarning, stacklevel=2)"];
D["original_init(self, *args, **kwargs)"];
A --> C;
C --> D;
D --> B;
```

## `deprecated.decorator.wrapper`

```mermaid
flowchart TD;
A("Begin: deprecated.decorator.wrapper");
B("End: deprecated.decorator.wrapper");
C["warnings.warn(message, LangGraphDeprecationWarning, stacklevel=2)"];
D("return: obj(*args, **kwargs)");
A --> C;
C --> D;
D --> B;
```

## `deprecated_parameter`

```mermaid
flowchart TD;
A("Begin: deprecated_parameter");
B("End: deprecated_parameter");
C{"if: arg_name in kwargs ?"};
D["warnings.warn(fParameter '{arg_name}' in function '{func.__name__}' is deprecated as of version {since} and will be removed in version {removal}. Use '{alternative}' parameter instead., category=LangGraphDeprecationWarning, stacklevel=2)"];
E("return: func(*args, **kwargs)");
F("return: cast(F, wrapper)");
G("return: decorator");
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
G --> B;
```

## `deprecated_parameter.decorator`

```mermaid
flowchart TD;
A("Begin: deprecated_parameter.decorator");
B("End: deprecated_parameter.decorator");
C{"if: arg_name in kwargs ?"};
D["warnings.warn(fParameter '{arg_name}' in function '{func.__name__}' is deprecated as of version {since} and will be removed in version {removal}. Use '{alternative}' parameter instead., category=LangGraphDeprecationWarning, stacklevel=2)"];
E("return: func(*args, **kwargs)");
F("return: cast(F, wrapper)");
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
F --> B;
```

## `deprecated_parameter.decorator.wrapper`

```mermaid
flowchart TD;
A("Begin: deprecated_parameter.decorator.wrapper");
B("End: deprecated_parameter.decorator.wrapper");
C{"if: arg_name in kwargs ?"};
D["warnings.warn(fParameter '{arg_name}' in function '{func.__name__}' is deprecated as of version {since} and will be removed in version {removal}. Use '{alternative}' parameter instead., category=LangGraphDeprecationWarning, stacklevel=2)"];
E("return: func(*args, **kwargs)");
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E --> B;
```

## `UntrackedValue.__init__`

```mermaid
flowchart TD;
A("Begin: UntrackedValue.__init__");
B("End: UntrackedValue.__init__");
C["super().__init__(typ)"];
D["self.guard = guard"];
E["self.value = MISSING"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `UntrackedValue.__eq__`

```mermaid
flowchart TD;
A("Begin: UntrackedValue.__eq__");
B("End: UntrackedValue.__eq__");
C("return: isinstance(value, UntrackedValue) and value.guard == self.guard");
A --> C;
C --> B;
```

## `UntrackedValue.ValueType`

```mermaid
flowchart TD;
A("Begin: UntrackedValue.ValueType");
B("End: UntrackedValue.ValueType");
C["'The type of the value stored in the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `UntrackedValue.UpdateType`

```mermaid
flowchart TD;
A("Begin: UntrackedValue.UpdateType");
B("End: UntrackedValue.UpdateType");
C["'The type of the update received by the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `UntrackedValue.checkpoint`

```mermaid
flowchart TD;
A("Begin: UntrackedValue.checkpoint");
B("End: UntrackedValue.checkpoint");
C("raise EmptyChannelError()");
A --> C;
C --> B;
```

## `UntrackedValue.from_checkpoint`

```mermaid
flowchart TD;
A("Begin: UntrackedValue.from_checkpoint");
B("End: UntrackedValue.from_checkpoint");
C["empty = self.__class__(self.typ, self.guard)"];
D["empty.key = self.key"];
E("return: empty");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `UntrackedValue.update`

```mermaid
flowchart TD;
A("Begin: UntrackedValue.update");
B("End: UntrackedValue.update");
C{"if: len(values) == 0 ?"};
D("return: False");
E{"if: len(values) != 1 and self.guard ?"};
F("raise InvalidUpdateError(f"At key '{self.key}': UntrackedValue(guard=True) can receive only one value per step. Use guard=False if you want to store any one of multiple values.")");
G["self.value = values[-1]"];
H("return: True");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
G --> H;
H --> B;
```

## `UntrackedValue.get`

```mermaid
flowchart TD;
A("Begin: UntrackedValue.get");
B("End: UntrackedValue.get");
C{"if: self.value is MISSING ?"};
D("raise EmptyChannelError()");
E("return: self.value");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `UntrackedValue.is_available`

```mermaid
flowchart TD;
A("Begin: UntrackedValue.is_available");
B("End: UntrackedValue.is_available");
C("return: self.value is not MISSING");
A --> C;
C --> B;
```

## `NamedBarrierValue.__init__`

```mermaid
flowchart TD;
A("Begin: NamedBarrierValue.__init__");
B("End: NamedBarrierValue.__init__");
C["super().__init__(typ)"];
D["self.names = names"];
E["self.seen: set[str] = set()"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `NamedBarrierValue.__eq__`

```mermaid
flowchart TD;
A("Begin: NamedBarrierValue.__eq__");
B("End: NamedBarrierValue.__eq__");
C("return: isinstance(value, NamedBarrierValue) and value.names == self.names");
A --> C;
C --> B;
```

## `NamedBarrierValue.ValueType`

```mermaid
flowchart TD;
A("Begin: NamedBarrierValue.ValueType");
B("End: NamedBarrierValue.ValueType");
C["'The type of the value stored in the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `NamedBarrierValue.UpdateType`

```mermaid
flowchart TD;
A("Begin: NamedBarrierValue.UpdateType");
B("End: NamedBarrierValue.UpdateType");
C["'The type of the update received by the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `NamedBarrierValue.checkpoint`

```mermaid
flowchart TD;
A("Begin: NamedBarrierValue.checkpoint");
B("End: NamedBarrierValue.checkpoint");
C("return: self.seen");
A --> C;
C --> B;
```

## `NamedBarrierValue.from_checkpoint`

```mermaid
flowchart TD;
A("Begin: NamedBarrierValue.from_checkpoint");
B("End: NamedBarrierValue.from_checkpoint");
C["empty = self.__class__(self.typ, self.names)"];
D["empty.key = self.key"];
E{"if: checkpoint is not None ?"};
F["empty.seen = checkpoint"];
G("return: empty");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
E -->|"F"| G;
G --> B;
```

## `NamedBarrierValue.update`

```mermaid
flowchart TD;
A("Begin: NamedBarrierValue.update");
B("End: NamedBarrierValue.update");
C["updated = False"];
K("return: updated");
subgraph "Begin: for value in values"
D[/"Begin: for value in values"\];
E[\"End: for value in values"/];
F{"if: value in self.names ?"};
G{"if: value not in self.seen ?"};
H["self.seen.add(value)"];
I["updated = True"];
J("raise InvalidUpdateError(f"At key '{self.key}': Value {value} not in {self.names}")");
end
A --> C;
E --> K;
K --> B;
C --> D;
D --> F;
F -->|"T"| G;
G -->|"T"| H;
H --> I;
F -->|"F"| J;
I --> E;
G -->|"F"| E;
J --> E;
```

## `NamedBarrierValue.get`

```mermaid
flowchart TD;
A("Begin: NamedBarrierValue.get");
B("End: NamedBarrierValue.get");
C{"if: self.seen != self.names ?"};
D("raise EmptyChannelError()");
E("return: None");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `NamedBarrierValue.is_available`

```mermaid
flowchart TD;
A("Begin: NamedBarrierValue.is_available");
B("End: NamedBarrierValue.is_available");
C("return: self.seen == self.names");
A --> C;
C --> B;
```

## `NamedBarrierValue.consume`

```mermaid
flowchart TD;
A("Begin: NamedBarrierValue.consume");
B("End: NamedBarrierValue.consume");
C{"if: self.seen == self.names ?"};
D["self.seen = set()"];
E("return: True");
F("return: False");
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| F;
F --> B;
```

## `BaseChannel.__init__`

```mermaid
flowchart TD;
A("Begin: BaseChannel.__init__");
B("End: BaseChannel.__init__");
C["self.typ = typ"];
D["self.key = key"];
A --> C;
C --> D;
D --> B;
```

## `BaseChannel.ValueType`

```mermaid
flowchart TD;
A("Begin: BaseChannel.ValueType");
B("End: BaseChannel.ValueType");
C["'The type of the value stored in the channel.'"];
A --> C;
C --> B;
```

## `BaseChannel.UpdateType`

```mermaid
flowchart TD;
A("Begin: BaseChannel.UpdateType");
B("End: BaseChannel.UpdateType");
C["'The type of the update received by the channel.'"];
A --> C;
C --> B;
```

## `BaseChannel.checkpoint`

```mermaid
flowchart TD;
A("Begin: BaseChannel.checkpoint");
B("End: BaseChannel.checkpoint");
C["Return a serializable representation of the channel's current state.\n        Raises EmptyChannelError if the channel is empty (never updated yet),\n        or doesn't support checkpoints."];
D("return: self.get()");
A --> C;
C --> D;
D --> B;
```

## `BaseChannel.from_checkpoint`

```mermaid
flowchart TD;
A("Begin: BaseChannel.from_checkpoint");
B("End: BaseChannel.from_checkpoint");
C["'Return a new identical channel, optionally initialized from a checkpoint.\n        If the checkpoint contains complex data structures, they should be copied.'"];
A --> C;
C --> B;
```

## `BaseChannel.update`

```mermaid
flowchart TD;
A("Begin: BaseChannel.update");
B("End: BaseChannel.update");
C["Update the channel's value with the given sequence of updates.\n        The order of the updates in the sequence is arbitrary.\n        This method is called by Pregel for all channels at the end of each step.\n        If there are no updates, it is called with an empty sequence.\n        Raises InvalidUpdateError if the sequence of updates is invalid.\n        Returns True if the channel was updated, False otherwise."];
A --> C;
C --> B;
```

## `BaseChannel.get`

```mermaid
flowchart TD;
A("Begin: BaseChannel.get");
B("End: BaseChannel.get");
C["'Return the current value of the channel.\n\n        Raises EmptyChannelError if the channel is empty (never updated yet).'"];
A --> C;
C --> B;
```

## `BaseChannel.consume`

```mermaid
flowchart TD;
A("Begin: BaseChannel.consume");
B("End: BaseChannel.consume");
C["'Mark the current value of the channel as consumed. By default, no-op.\n        This is called by Pregel before the start of the next step, for all\n        channels that triggered a node. If the channel was updated, return True.\n        '"];
D("return: False");
A --> C;
C --> D;
D --> B;
```

## `BaseChannel.is_available`

```mermaid
flowchart TD;
A("Begin: BaseChannel.is_available");
B("End: BaseChannel.is_available");
C["'Return True if the channel is available (not empty), False otherwise.\n        Subclasses should override this method to provide a more efficient\n        implementation than calling get() and catching EmptyChannelError.\n        '"];
H{"except EmptyChannelError ?"};
I("return: False");
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F["self.get()"];
G("return: True");
end
A --> C;
E --> H;
H -->|"T"| I;
I --> B;
H -->|"F"| B;
C --> D;
D --> F;
F --> G;
G --> E;
```

## `_strip_extras`

```mermaid
flowchart TD;
A("Begin: _strip_extras");
B("End: _strip_extras");
C["'Strips Annotated, Required and NotRequired from a given type.'"];
D{"if: hasattr(t, '__origin__') ?"};
E("return: _strip_extras(t.__origin__)");
F{"if: hasattr(t, '__origin__') and t.__origin__ in (Required, NotRequired) ?"};
G("return: _strip_extras(t.__args__[0])");
H("return: t");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H --> B;
```

## `BinaryOperatorAggregate.__init__`

```mermaid
flowchart TD;
A("Begin: BinaryOperatorAggregate.__init__");
B("End: BinaryOperatorAggregate.__init__");
C["super().__init__(typ)"];
D["self.operator = operator"];
E["typ = _strip_extras(typ)"];
F{"if: typ in (collections.abc.Sequence, collections.abc.MutableSequence) ?"};
G["typ = list"];
H{"if: typ in (collections.abc.Set, collections.abc.MutableSet) ?"};
I["typ = set"];
J{"if: typ in (collections.abc.Mapping, collections.abc.MutableMapping) ?"};
K["typ = dict"];
O{"except Exception ?"};
P["self.value = MISSING"];
subgraph "Begin: try"
L[/"Begin: try"\];
M[\"End: try"/];
N["self.value = typ()"];
end
A --> C;
C --> D;
D --> E;
E --> F;
F -->|"T"| G;
G --> H;
F -->|"F"| H;
H -->|"T"| I;
I --> J;
H -->|"F"| J;
J -->|"T"| K;
M --> O;
O -->|"T"| P;
P --> B;
O -->|"F"| B;
K --> L;
J -->|"F"| L;
L --> N;
N --> M;
```

## `BinaryOperatorAggregate.__eq__`

```mermaid
flowchart TD;
A("Begin: BinaryOperatorAggregate.__eq__");
B("End: BinaryOperatorAggregate.__eq__");
C("return: isinstance(value, BinaryOperatorAggregate) and (value.operator is self.operator if value.operator.__name__ != '<lambda>' and self.operator.__name__ != '<lambda>' else True)");
A --> C;
C --> B;
```

## `BinaryOperatorAggregate.ValueType`

```mermaid
flowchart TD;
A("Begin: BinaryOperatorAggregate.ValueType");
B("End: BinaryOperatorAggregate.ValueType");
C["'The type of the value stored in the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `BinaryOperatorAggregate.UpdateType`

```mermaid
flowchart TD;
A("Begin: BinaryOperatorAggregate.UpdateType");
B("End: BinaryOperatorAggregate.UpdateType");
C["'The type of the update received by the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `BinaryOperatorAggregate.from_checkpoint`

```mermaid
flowchart TD;
A("Begin: BinaryOperatorAggregate.from_checkpoint");
B("End: BinaryOperatorAggregate.from_checkpoint");
C["empty = self.__class__(self.typ, self.operator)"];
D["empty.key = self.key"];
E{"if: checkpoint is not None ?"};
F["empty.value = checkpoint"];
G("return: empty");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
E -->|"F"| G;
G --> B;
```

## `BinaryOperatorAggregate.update`

```mermaid
flowchart TD;
A("Begin: BinaryOperatorAggregate.update");
B("End: BinaryOperatorAggregate.update");
C{"if: not values ?"};
D("return: False");
E{"if: self.value is MISSING ?"};
F["self.value = values[0]"];
G["values = values[1:]"];
K("return: True");
subgraph "Begin: for value in values"
H[/"Begin: for value in values"\];
I[\"End: for value in values"/];
J["self.value = self.operator(self.value, value)"];
end
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
F --> G;
I --> K;
K --> B;
G --> H;
E -->|"F"| H;
H --> J;
J --> I;
```

## `BinaryOperatorAggregate.get`

```mermaid
flowchart TD;
A("Begin: BinaryOperatorAggregate.get");
B("End: BinaryOperatorAggregate.get");
C{"if: self.value is MISSING ?"};
D("raise EmptyChannelError()");
E("return: self.value");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `BinaryOperatorAggregate.is_available`

```mermaid
flowchart TD;
A("Begin: BinaryOperatorAggregate.is_available");
B("End: BinaryOperatorAggregate.is_available");
C("return: self.value is not MISSING");
A --> C;
C --> B;
```

## `EphemeralValue.__init__`

```mermaid
flowchart TD;
A("Begin: EphemeralValue.__init__");
B("End: EphemeralValue.__init__");
C["super().__init__(typ)"];
D["self.guard = guard"];
E["self.value = MISSING"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `EphemeralValue.__eq__`

```mermaid
flowchart TD;
A("Begin: EphemeralValue.__eq__");
B("End: EphemeralValue.__eq__");
C("return: isinstance(value, EphemeralValue) and value.guard == self.guard");
A --> C;
C --> B;
```

## `EphemeralValue.ValueType`

```mermaid
flowchart TD;
A("Begin: EphemeralValue.ValueType");
B("End: EphemeralValue.ValueType");
C["'The type of the value stored in the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `EphemeralValue.UpdateType`

```mermaid
flowchart TD;
A("Begin: EphemeralValue.UpdateType");
B("End: EphemeralValue.UpdateType");
C["'The type of the update received by the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `EphemeralValue.from_checkpoint`

```mermaid
flowchart TD;
A("Begin: EphemeralValue.from_checkpoint");
B("End: EphemeralValue.from_checkpoint");
C["empty = self.__class__(self.typ, self.guard)"];
D["empty.key = self.key"];
E{"if: checkpoint is not None ?"};
F["empty.value = checkpoint"];
G("return: empty");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
E -->|"F"| G;
G --> B;
```

## `EphemeralValue.update`

```mermaid
flowchart TD;
A("Begin: EphemeralValue.update");
B("End: EphemeralValue.update");
C{"if: len(values) == 0 ?"};
D{"if: self.value is not MISSING ?"};
E["self.value = MISSING"];
F("return: True");
G("return: False");
H{"if: len(values) != 1 and self.guard ?"};
I("raise InvalidUpdateError(f"At key '{self.key}': EphemeralValue(guard=True) can receive only one value per step. Use guard=False if you want to store any one of multiple values.")");
J["self.value = values[-1]"];
K("return: True");
A --> C;
C -->|"T"| D;
D -->|"T"| E;
E --> F;
D -->|"F"| G;
C -->|"F"| H;
H -->|"T"| I;
H -->|"F"| J;
J --> K;
K --> B;
```

## `EphemeralValue.get`

```mermaid
flowchart TD;
A("Begin: EphemeralValue.get");
B("End: EphemeralValue.get");
C{"if: self.value is MISSING ?"};
D("raise EmptyChannelError()");
E("return: self.value");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `EphemeralValue.is_available`

```mermaid
flowchart TD;
A("Begin: EphemeralValue.is_available");
B("End: EphemeralValue.is_available");
C("return: self.value is not MISSING");
A --> C;
C --> B;
```

## `flatten`

```mermaid
flowchart TD;
A("Begin: flatten");
B("End: flatten");
subgraph "Begin: for value in values"
C[/"Begin: for value in values"\];
D[\"End: for value in values"/];
E{"if: isinstance(value, list) ?"};
F["(yield from value)"];
G["(yield value)"];
end
D --> B;
A --> C;
C --> E;
E -->|"T"| F;
E -->|"F"| G;
F --> D;
G --> D;
```

## `Topic.__init__`

```mermaid
flowchart TD;
A("Begin: Topic.__init__");
B("End: Topic.__init__");
C["super().__init__(typ)"];
D["self.accumulate = accumulate"];
E["self.values = list[Value]()"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `Topic.__eq__`

```mermaid
flowchart TD;
A("Begin: Topic.__eq__");
B("End: Topic.__eq__");
C("return: isinstance(value, Topic) and value.accumulate == self.accumulate");
A --> C;
C --> B;
```

## `Topic.ValueType`

```mermaid
flowchart TD;
A("Begin: Topic.ValueType");
B("End: Topic.ValueType");
C["'The type of the value stored in the channel.'"];
D("return: Sequence[self.typ]");
A --> C;
C --> D;
D --> B;
```

## `Topic.UpdateType`

```mermaid
flowchart TD;
A("Begin: Topic.UpdateType");
B("End: Topic.UpdateType");
C["'The type of the update received by the channel.'"];
D("return: Union[self.typ, list[self.typ]]");
A --> C;
C --> D;
D --> B;
```

## `Topic.checkpoint`

```mermaid
flowchart TD;
A("Begin: Topic.checkpoint");
B("End: Topic.checkpoint");
C("return: self.values");
A --> C;
C --> B;
```

## `Topic.from_checkpoint`

```mermaid
flowchart TD;
A("Begin: Topic.from_checkpoint");
B("End: Topic.from_checkpoint");
C["empty = self.__class__(self.typ, self.accumulate)"];
D["empty.key = self.key"];
E{"if: checkpoint is not None ?"};
F{"if: isinstance(checkpoint, tuple) ?"};
G["empty.values = checkpoint[1]"];
H["empty.values = checkpoint"];
I("return: empty");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F -->|"T"| G;
F -->|"F"| H;
G --> I;
H --> I;
E -->|"F"| I;
I --> B;
```

## `Topic.update`

```mermaid
flowchart TD;
A("Begin: Topic.update");
B("End: Topic.update");
C["current = list(self.values)"];
D{"if: not self.accumulate ?"};
E["self.values = list[Value]()"];
F{"if: (flat_values := flatten(values)) ?"};
G["self.values.extend(flat_values)"];
H("return: self.values != current");
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| F;
F -->|"T"| G;
G --> H;
F -->|"F"| H;
H --> B;
```

## `Topic.get`

```mermaid
flowchart TD;
A("Begin: Topic.get");
B("End: Topic.get");
C{"if: self.values ?"};
D("return: list(self.values)");
E("raise EmptyChannelError");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
D --> B;
E --> B;
```

## `Topic.is_available`

```mermaid
flowchart TD;
A("Begin: Topic.is_available");
B("End: Topic.is_available");
C("return: bool(self.values)");
A --> C;
C --> B;
```

## `DynamicBarrierValue.__init__`

```mermaid
flowchart TD;
A("Begin: DynamicBarrierValue.__init__");
B("End: DynamicBarrierValue.__init__");
C["super().__init__(typ)"];
D["self.names = None"];
E["self.seen = set()"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `DynamicBarrierValue.__eq__`

```mermaid
flowchart TD;
A("Begin: DynamicBarrierValue.__eq__");
B("End: DynamicBarrierValue.__eq__");
C("return: isinstance(value, DynamicBarrierValue) and value.names == self.names");
A --> C;
C --> B;
```

## `DynamicBarrierValue.ValueType`

```mermaid
flowchart TD;
A("Begin: DynamicBarrierValue.ValueType");
B("End: DynamicBarrierValue.ValueType");
C["'The type of the value stored in the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `DynamicBarrierValue.UpdateType`

```mermaid
flowchart TD;
A("Begin: DynamicBarrierValue.UpdateType");
B("End: DynamicBarrierValue.UpdateType");
C["'The type of the update received by the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `DynamicBarrierValue.checkpoint`

```mermaid
flowchart TD;
A("Begin: DynamicBarrierValue.checkpoint");
B("End: DynamicBarrierValue.checkpoint");
C("return: (self.names, self.seen)");
A --> C;
C --> B;
```

## `DynamicBarrierValue.from_checkpoint`

```mermaid
flowchart TD;
A("Begin: DynamicBarrierValue.from_checkpoint");
B("End: DynamicBarrierValue.from_checkpoint");
C["empty = self.__class__(self.typ)"];
D["empty.key = self.key"];
E{"if: checkpoint is not None ?"};
F["(names, seen) = checkpoint"];
G["empty.names = names if names is not None else None"];
H["empty.seen = seen"];
I("return: empty");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
G --> H;
H --> I;
E -->|"F"| I;
I --> B;
```

## `DynamicBarrierValue.update`

```mermaid
flowchart TD;
A("Begin: DynamicBarrierValue.update");
B("End: DynamicBarrierValue.update");
C{"if: (wait_for_names := [v for v in values if isinstance(v, WaitForNames)]) ?"};
D{"if: len(wait_for_names) > 1 ?"};
E("raise InvalidUpdateError(f"At key '{self.key}': Received multiple WaitForNames updates in the same step.")");
F["self.names = wait_for_names[0].names"];
G("return: True");
H{"if: self.names is not None ?"};
I["updated = False"];
Q("return: updated");
subgraph "Begin: for value in values"
J[/"Begin: for value in values"\];
K[\"End: for value in values"/];
L{"if: value in self.names ?"};
M{"if: value not in self.seen ?"};
N["self.seen.add(value)"];
O["updated = True"];
P("raise InvalidUpdateError(f'Value {value} not in {self.names}')");
end
A --> C;
C -->|"T"| D;
D -->|"T"| E;
D -->|"F"| F;
F --> G;
C -->|"F"| H;
H -->|"T"| I;
K --> Q;
G --> B;
Q --> B;
H -->|"F"| B;
I --> J;
J --> L;
L -->|"T"| M;
M -->|"T"| N;
N --> O;
L -->|"F"| P;
O --> K;
M -->|"F"| K;
P --> K;
```

## `DynamicBarrierValue.get`

```mermaid
flowchart TD;
A("Begin: DynamicBarrierValue.get");
B("End: DynamicBarrierValue.get");
C{"if: self.seen != self.names ?"};
D("raise EmptyChannelError()");
E("return: None");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `DynamicBarrierValue.is_available`

```mermaid
flowchart TD;
A("Begin: DynamicBarrierValue.is_available");
B("End: DynamicBarrierValue.is_available");
C("return: self.seen == self.names");
A --> C;
C --> B;
```

## `DynamicBarrierValue.consume`

```mermaid
flowchart TD;
A("Begin: DynamicBarrierValue.consume");
B("End: DynamicBarrierValue.consume");
C{"if: self.seen == self.names ?"};
D["self.seen = set()"];
E["self.names = None"];
F("return: True");
G("return: False");
A --> C;
C -->|"T"| D;
D --> E;
E --> F;
C -->|"F"| G;
G --> B;
```

## `LastValue.__init__`

```mermaid
flowchart TD;
A("Begin: LastValue.__init__");
B("End: LastValue.__init__");
C["super().__init__(typ, key)"];
D["self.value = MISSING"];
A --> C;
C --> D;
D --> B;
```

## `LastValue.__eq__`

```mermaid
flowchart TD;
A("Begin: LastValue.__eq__");
B("End: LastValue.__eq__");
C("return: isinstance(value, LastValue)");
A --> C;
C --> B;
```

## `LastValue.ValueType`

```mermaid
flowchart TD;
A("Begin: LastValue.ValueType");
B("End: LastValue.ValueType");
C["'The type of the value stored in the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `LastValue.UpdateType`

```mermaid
flowchart TD;
A("Begin: LastValue.UpdateType");
B("End: LastValue.UpdateType");
C["'The type of the update received by the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `LastValue.from_checkpoint`

```mermaid
flowchart TD;
A("Begin: LastValue.from_checkpoint");
B("End: LastValue.from_checkpoint");
C["empty = self.__class__(self.typ)"];
D["empty.key = self.key"];
E{"if: checkpoint is not None ?"};
F["empty.value = checkpoint"];
G("return: empty");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
E -->|"F"| G;
G --> B;
```

## `LastValue.update`

```mermaid
flowchart TD;
A("Begin: LastValue.update");
B("End: LastValue.update");
C{"if: len(values) == 0 ?"};
D("return: False");
E{"if: len(values) != 1 ?"};
F["msg = create_error_message(message=f"At key '{self.key}': Can receive only one value per step. Use an Annotated key to handle multiple values.", error_code=ErrorCode.INVALID_CONCURRENT_GRAPH_UPDATE)"];
G("raise InvalidUpdateError(msg)");
H["self.value = values[-1]"];
I("return: True");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
F --> G;
E -->|"F"| H;
H --> I;
I --> B;
```

## `LastValue.get`

```mermaid
flowchart TD;
A("Begin: LastValue.get");
B("End: LastValue.get");
C{"if: self.value is MISSING ?"};
D("raise EmptyChannelError()");
E("return: self.value");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `LastValue.is_available`

```mermaid
flowchart TD;
A("Begin: LastValue.is_available");
B("End: LastValue.is_available");
C("return: self.value is not MISSING");
A --> C;
C --> B;
```

## `AnyValue.__init__`

```mermaid
flowchart TD;
A("Begin: AnyValue.__init__");
B("End: AnyValue.__init__");
C["super().__init__(typ, key)"];
D["self.value = MISSING"];
A --> C;
C --> D;
D --> B;
```

## `AnyValue.__eq__`

```mermaid
flowchart TD;
A("Begin: AnyValue.__eq__");
B("End: AnyValue.__eq__");
C("return: isinstance(value, AnyValue)");
A --> C;
C --> B;
```

## `AnyValue.ValueType`

```mermaid
flowchart TD;
A("Begin: AnyValue.ValueType");
B("End: AnyValue.ValueType");
C["'The type of the value stored in the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `AnyValue.UpdateType`

```mermaid
flowchart TD;
A("Begin: AnyValue.UpdateType");
B("End: AnyValue.UpdateType");
C["'The type of the update received by the channel.'"];
D("return: self.typ");
A --> C;
C --> D;
D --> B;
```

## `AnyValue.from_checkpoint`

```mermaid
flowchart TD;
A("Begin: AnyValue.from_checkpoint");
B("End: AnyValue.from_checkpoint");
C["empty = self.__class__(self.typ)"];
D["empty.key = self.key"];
E{"if: checkpoint is not None ?"};
F["empty.value = checkpoint"];
G("return: empty");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
E -->|"F"| G;
G --> B;
```

## `AnyValue.update`

```mermaid
flowchart TD;
A("Begin: AnyValue.update");
B("End: AnyValue.update");
C{"if: len(values) == 0 ?"};
D{"if: self.value is MISSING ?"};
E("return: False");
F["self.value = MISSING"];
G("return: True");
H["self.value = values[-1]"];
I("return: True");
A --> C;
C -->|"T"| D;
D -->|"T"| E;
D -->|"F"| F;
F --> G;
C -->|"F"| H;
H --> I;
I --> B;
```

## `AnyValue.get`

```mermaid
flowchart TD;
A("Begin: AnyValue.get");
B("End: AnyValue.get");
C{"if: self.value is MISSING ?"};
D("raise EmptyChannelError()");
E("return: self.value");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `AnyValue.is_available`

```mermaid
flowchart TD;
A("Begin: AnyValue.is_available");
B("End: AnyValue.is_available");
C("return: self.value is not MISSING");
A --> C;
C --> B;
```

## `create_error_message`

```mermaid
flowchart TD;
A("Begin: create_error_message");
B("End: create_error_message");
C("return: f'{message}\nFor troubleshooting, visit: https://python.langchain.com/docs/troubleshooting/errors/{error_code.value}'");
A --> C;
C --> B;
```

## `GraphInterrupt.__init__`

```mermaid
flowchart TD;
A("Begin: GraphInterrupt.__init__");
B("End: GraphInterrupt.__init__");
C["super().__init__(interrupts)"];
A --> C;
C --> B;
```

## `NodeInterrupt.__init__`

```mermaid
flowchart TD;
A("Begin: NodeInterrupt.__init__");
B("End: NodeInterrupt.__init__");
C["super().__init__([Interrupt(value=value)])"];
A --> C;
C --> B;
```

## `GraphDelegate.__init__`

```mermaid
flowchart TD;
A("Begin: GraphDelegate.__init__");
B("End: GraphDelegate.__init__");
C["super().__init__(*args)"];
A --> C;
C --> B;
```

## `ParentCommand.__init__`

```mermaid
flowchart TD;
A("Begin: ParentCommand.__init__");
B("End: ParentCommand.__init__");
C["super().__init__(command)"];
A --> C;
C --> B;
```

## `ChannelRead.config_specs`

```mermaid
flowchart TD;
A("Begin: ChannelRead.config_specs");
B("End: ChannelRead.config_specs");
C("return: [ConfigurableFieldSpec(id=CONFIG_KEY_READ, name=CONFIG_KEY_READ, description=None, default=None, annotation=None)]");
A --> C;
C --> B;
```

## `ChannelRead.__init__`

```mermaid
flowchart TD;
A("Begin: ChannelRead.__init__");
B("End: ChannelRead.__init__");
C["super().__init__(func=self._read, afunc=self._aread, tags=tags, name=None, func_accepts_config=True)"];
D["self.fresh = fresh"];
E["self.mapper = mapper"];
F["self.channel = channel"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `ChannelRead.get_name`

```mermaid
flowchart TD;
A("Begin: ChannelRead.get_name");
B("End: ChannelRead.get_name");
C{"if: name ?"};
D{"if: isinstance(self.channel, str) ?"};
E["name = f'ChannelRead<{self.channel}>'"];
F["name = f"ChannelRead<{','.join(self.channel)}>""];
G("return: super().get_name(suffix, name=name)");
A --> C;
C -->|"F"| D;
D -->|"T"| E;
D -->|"F"| F;
C -->|"T"| G;
E --> G;
F --> G;
G --> B;
```

## `ChannelRead._read`

```mermaid
flowchart TD;
A("Begin: ChannelRead._read");
B("End: ChannelRead._read");
C("return: self.do_read(config, select=self.channel, fresh=self.fresh, mapper=self.mapper)");
A --> C;
C --> B;
```

## `ChannelRead.do_read`

```mermaid
flowchart TD;
A("Begin: ChannelRead.do_read");
B("End: ChannelRead.do_read");
F{"except KeyError ?"};
G("raise RuntimeError('Not configured with a read functionMake sure to call in the context of a Pregel process')");
H{"if: mapper ?"};
I("return: mapper(read(select, fresh))");
J("return: read(select, fresh)");
subgraph "Begin: try"
C[/"Begin: try"\];
D[\"End: try"/];
E["read: READ_TYPE = config[CONF][CONFIG_KEY_READ]"];
end
D --> F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
H -->|"F"| J;
I --> B;
J --> B;
A --> C;
C --> E;
E --> D;
```

## `PregelNode.__init__`

```mermaid
flowchart TD;
A("Begin: PregelNode.__init__");
B("End: PregelNode.__init__");
C["self.channels = channels"];
D["self.triggers = list(triggers)"];
E["self.mapper = mapper"];
F["self.writers = writers or []"];
G["self.bound = bound if bound is not None else DEFAULT_BOUND"];
H["self.retry_policy = retry_policy"];
I["self.tags = tags"];
J["self.metadata = metadata"];
K{"if: subgraphs is not None ?"};
L["self.subgraphs = subgraphs"];
M{"if: self.bound is not DEFAULT_BOUND ?"};
Q{"except Exception ?"};
R["subgraph = None"];
S{"if: subgraph ?"};
T["self.subgraphs = [subgraph]"];
U["self.subgraphs = []"];
V["self.subgraphs = []"];
subgraph "Begin: try"
N[/"Begin: try"\];
O[\"End: try"/];
P["subgraph = find_subgraph_pregel(self.bound)"];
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
K -->|"T"| L;
K -->|"F"| M;
O --> Q;
Q -->|"T"| R;
R --> S;
Q -->|"F"| S;
S -->|"T"| T;
S -->|"F"| U;
M -->|"F"| V;
L --> B;
T --> B;
U --> B;
V --> B;
M -->|"T"| N;
N --> P;
P --> O;
```

## `PregelNode.copy`

```mermaid
flowchart TD;
A("Begin: PregelNode.copy");
B("End: PregelNode.copy");
C["attrs = {**self.__dict__, **update}"];
D("return: PregelNode(**attrs)");
A --> C;
C --> D;
D --> B;
```

## `PregelNode.flat_writers`

```mermaid
flowchart TD;
A("Begin: PregelNode.flat_writers");
B("End: PregelNode.flat_writers");
C["'Get writers with optimizations applied. Dedupes consecutive ChannelWrites.'"];
D["writers = self.writers.copy()"];
I("return: writers");
subgraph "Begin: while len(writers) > 1 and isinstance(writers[-1], ChannelWrite) and isinstance(writers[-2], ChannelWrite)"
E[/"Begin: while len(writers) > 1 and isinstance(writers[-1], ChannelWrite) and isinstance(writers[-2], ChannelWrite)"\];
F[\"End: while len(writers) > 1 and isinstance(writers[-1], ChannelWrite) and isinstance(writers[-2], ChannelWrite)"/];
G["writers[-2] = ChannelWrite(writes=writers[-2].writes + writers[-1].writes, tags=writers[-2].tags)"];
H["writers.pop()"];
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

## `PregelNode.node`

```mermaid
flowchart TD;
A("Begin: PregelNode.node");
B("End: PregelNode.node");
C["'Get a runnable that combines `bound` and `writers`.'"];
D["writers = self.flat_writers"];
E{"if: self.bound is DEFAULT_BOUND and not writers ?"};
F("return: None");
G{"if: self.bound is DEFAULT_BOUND and len(writers) == 1 ?"};
H("return: writers[0]");
I{"if: self.bound is DEFAULT_BOUND ?"};
J("return: RunnableSeq(*writers)");
K{"if: writers ?"};
L("return: RunnableSeq(self.bound, *writers)");
M("return: self.bound");
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
G -->|"F"| I;
I -->|"T"| J;
I -->|"F"| K;
K -->|"T"| L;
K -->|"F"| M;
F --> B;
H --> B;
J --> B;
L --> B;
M --> B;
```

## `PregelNode.join`

```mermaid
flowchart TD;
A("Begin: PregelNode.join");
B("End: PregelNode.join");
C("return: self.copy(update=dict(channels={**self.channels, **{chan: chan for chan in channels}}))");
A --> C;
C --> B;
```

## `PregelNode.__or__`

```mermaid
flowchart TD;
A("Begin: PregelNode.__or__");
B("End: PregelNode.__or__");
C{"if: isinstance(other, Runnable) and ChannelWrite.is_writer(other) ?"};
D("return: self.copy(update=dict(writers=[*self.writers, other]))");
E{"if: self.bound is DEFAULT_BOUND ?"};
F("return: self.copy(update=dict(bound=coerce_to_runnable(other)))");
G("return: self.copy(update=dict(bound=RunnableSeq(self.bound, other)))");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
D --> B;
F --> B;
G --> B;
```

## `PregelNode.pipe`

```mermaid
flowchart TD;
A("Begin: PregelNode.pipe");
B("End: PregelNode.pipe");
F("return: self");
subgraph "Begin: for other in others"
C[/"Begin: for other in others"\];
D[\"End: for other in others"/];
E["self = self | other"];
end
D --> F;
F --> B;
A --> C;
C --> E;
E --> D;
```

## `PregelNode.__ror__`

```mermaid
flowchart TD;
A("Begin: PregelNode.__ror__");
B("End: PregelNode.__ror__");
C("raise NotImplementedError()");
A --> C;
C --> B;
```

## `PregelNode.invoke`

```mermaid
flowchart TD;
A("Begin: PregelNode.invoke");
B("End: PregelNode.invoke");
C("return: self.bound.invoke(input, merge_configs({'metadata': self.metadata, 'tags': self.tags}, config), **kwargs)");
A --> C;
C --> B;
```

## `PregelNode.stream`

```mermaid
flowchart TD;
A("Begin: PregelNode.stream");
B("End: PregelNode.stream");
C["(yield from self.bound.stream(input, merge_configs({'metadata': self.metadata, 'tags': self.tags}, config), **kwargs))"];
A --> C;
C --> B;
```

## `ChannelWrite.__init__`

```mermaid
flowchart TD;
A("Begin: ChannelWrite.__init__");
B("End: ChannelWrite.__init__");
C["super().__init__(func=self._write, afunc=self._awrite, name=None, tags=tags, func_accepts_config=True)"];
D["self.writes = cast(list[Union[ChannelWriteEntry, ChannelWriteTupleEntry, Send]], writes)"];
A --> C;
C --> D;
D --> B;
```

## `ChannelWrite.get_name`

```mermaid
flowchart TD;
A("Begin: ChannelWrite.get_name");
B("End: ChannelWrite.get_name");
C{"if: not name ?"};
D["name = f"ChannelWrite<{','.join(w.channel if isinstance(w, ChannelWriteEntry) else '...' if isinstance(w, ChannelWriteTupleEntry) else w.node for w in self.writes)}>""];
E("return: super().get_name(suffix, name=name)");
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E --> B;
```

## `ChannelWrite.config_specs`

```mermaid
flowchart TD;
A("Begin: ChannelWrite.config_specs");
B("End: ChannelWrite.config_specs");
C("return: [ConfigurableFieldSpec(id=CONFIG_KEY_SEND, name=CONFIG_KEY_SEND, description=None, default=None, annotation=None)]");
A --> C;
C --> B;
```

## `ChannelWrite._write`

```mermaid
flowchart TD;
A("Begin: ChannelWrite._write");
B("End: ChannelWrite._write");
C["writes = [ChannelWriteEntry(write.channel, input, write.skip_none, write.mapper) if isinstance(write, ChannelWriteEntry) and write.value is PASSTHROUGH else ChannelWriteTupleEntry(write.mapper, input) if isinstance(write, ChannelWriteTupleEntry) and write.value is PASSTHROUGH else write for write in self.writes]"];
D["self.do_write(config, writes)"];
E("return: input");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `ChannelWrite.do_write`

```mermaid
flowchart TD;
A("Begin: ChannelWrite.do_write");
B("End: ChannelWrite.do_write");
M["tuples: list[tuple[str, Any]] = []"];
AC["write: TYPE_SEND = config[CONF][CONFIG_KEY_SEND]"];
AD["write(tuples)"];
subgraph "Begin: for w in writes"
C[/"Begin: for w in writes"\];
D[\"End: for w in writes"/];
E{"if: isinstance(w, ChannelWriteEntry) ?"};
F{"if: w.channel == TASKS ?"};
G("raise InvalidUpdateError('Cannot write to the reserved channel TASKS')");
H{"if: w.value is PASSTHROUGH ?"};
I("raise InvalidUpdateError('PASSTHROUGH value must be replaced')");
J{"if: isinstance(w, ChannelWriteTupleEntry) ?"};
K{"if: w.value is PASSTHROUGH ?"};
L("raise InvalidUpdateError('PASSTHROUGH value must be replaced')");
end
subgraph "Begin: for w in writes"
N[/"Begin: for w in writes"\];
O[\"End: for w in writes"/];
P{"if: isinstance(w, Send) ?"};
Q["tuples.append((TASKS, w))"];
R{"if: isinstance(w, ChannelWriteTupleEntry) ?"};
S{"if: (ww := w.mapper(w.value)) ?"};
T["tuples.extend(ww)"];
U{"if: isinstance(w, ChannelWriteEntry) ?"};
V["value = w.mapper(w.value) if w.mapper is not None else w.value"];
W{"if: value is SKIP_WRITE ?"};
X["continue"];
Y{"if: w.skip_none and value is None ?"};
Z["continue"];
AA["tuples.append((w.channel, value))"];
AB("raise ValueError(f'Invalid write entry: {w}')");
end
D --> M;
O --> AC;
AC --> AD;
AD --> B;
A --> C;
C --> E;
E -->|"T"| F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
H -->|"F"| J;
E -->|"F"| J;
J -->|"T"| K;
K -->|"T"| L;
L --> D;
K -->|"F"| D;
J -->|"F"| D;
M --> N;
N --> P;
P -->|"T"| Q;
P -->|"F"| R;
R -->|"T"| S;
S -->|"T"| T;
R -->|"F"| U;
U -->|"T"| V;
V --> W;
W -->|"T"| X;
X --> N;
W -->|"F"| Y;
Y -->|"T"| Z;
Z --> N;
Y -->|"F"| AA;
U -->|"F"| AB;
Q --> O;
T --> O;
S -->|"F"| O;
AA --> O;
AB --> O;
```

## `ChannelWrite.is_writer`

```mermaid
flowchart TD;
A("Begin: ChannelWrite.is_writer");
B("End: ChannelWrite.is_writer");
C["'Used by PregelNode to distinguish between writers and other runnables.'"];
D("return: isinstance(runnable, ChannelWrite) or getattr(runnable, '_is_channel_writer', False) is True");
A --> C;
C --> D;
D --> B;
```

## `ChannelWrite.register_writer`

```mermaid
flowchart TD;
A("Begin: ChannelWrite.register_writer");
B("End: ChannelWrite.register_writer");
C["'Used to mark a runnable as a writer, so that it can be detected by is_writer.\n        Instances of ChannelWrite are automatically marked as writers.'"];
D["object.__setattr__(runnable, '_is_channel_writer', True)"];
E("return: runnable");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `FuturesDict.__init__`

```mermaid
flowchart TD;
A("Begin: FuturesDict.__init__");
B("End: FuturesDict.__init__");
C["super().__init__()"];
D["self.lock = threading.Lock()"];
E["self.event = event"];
F["self.callback = callback"];
G["self.counter = 0"];
H["self.done: set[F] = set()"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> H;
H --> B;
```

## `FuturesDict.__setitem__`

```mermaid
flowchart TD;
A("Begin: FuturesDict.__setitem__");
B("End: FuturesDict.__setitem__");
C["super().__setitem__(key, value)"];
D{"if: value is not None ?"};
I["key.add_done_callback(partial(self.on_done, value))"];
subgraph "Begin: with self.lock"
E[/"Begin: with self.lock"\];
F[\"End: with self.lock"/];
G["self.event.clear()"];
H["self.counter += 1"];
end
A --> C;
C --> D;
F --> I;
I --> B;
D -->|"F"| B;
D -->|"T"| E;
E --> G;
G --> H;
H --> F;
```

## `FuturesDict.on_done`

```mermaid
flowchart TD;
A("Begin: FuturesDict.on_done");
B("End: FuturesDict.on_done");
subgraph "Begin: try"
C[/"Begin: try"\];
D[\"End: try"/];
E["self.callback()(task, _exception(fut))"];
end
D --> B;
A --> C;
C --> E;
E --> D;
```

## `PregelRunner.__init__`

```mermaid
flowchart TD;
A("Begin: PregelRunner.__init__");
B("End: PregelRunner.__init__");
C["self.submit = submit"];
D["self.put_writes = put_writes"];
E["self.use_astream = use_astream"];
F["self.node_finished = node_finished"];
G["self.schedule_task = schedule_task"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `PregelRunner.tick`

```mermaid
flowchart TD;
A("Begin: PregelRunner.tick");
B("End: PregelRunner.tick");
C["tasks = tuple(tasks)"];
D["futures = FuturesDict(callback=weakref.WeakMethod(self.commit), event=threading.Event(), future_type=concurrent.futures.Future)"];
E["(yield)"];
F{"if: len(tasks) == 1 and timeout is None and get_waiter is None ?"};
G["t = tasks[0]"];
L{"except Exception as exc ?"};
M["self.commit(t, exc)"];
N{"if: reraise and futures ?"};
O["fut: concurrent.futures.Future = concurrent.futures.Future()"];
P["fut.set_exception(exc)"];
Q["futures.done.add(fut)"];
R{"if: reraise ?"};
S("raise ");
T{"if: not futures ?"};
U("return: ");
V["tasks = ()"];
W{"if: get_waiter is not None ?"};
X["futures[get_waiter()] = None"];
AD["end_time = timeout + time.monotonic() if timeout else None"];
AS["futures.event.wait(timeout=max(0, end_time - time.monotonic()) if end_time else None)"];
AT["(yield)"];
AU["_panic_or_proceed(futures.done.union(f for f, t in futures.items() if t is not None), panic=reraise)"];
subgraph "Begin: try"
H[/"Begin: try"\];
I[\"End: try"/];
J["run_with_retry(t, retry_policy, configurable={CONFIG_KEY_CALL: partial(_call, weakref.ref(t), retry=retry_policy, futures=weakref.ref(futures), schedule_task=self.schedule_task, submit=self.submit, reraise=reraise)})"];
K["self.commit(t, None)"];
end
subgraph "Begin: for t in tasks"
Y[/"Begin: for t in tasks"\];
Z[\"End: for t in tasks"/];
AA{"if: not t.writes ?"};
AB["fut = self.submit()(run_with_retry, t, retry_policy, configurable={CONFIG_KEY_CALL: partial(_call, weakref.ref(t), retry=retry_policy, futures=weakref.ref(futures), schedule_task=self.schedule_task, submit=self.submit, reraise=reraise)}, __reraise_on_exit__=reraise)"];
AC["futures[fut] = t"];
end
subgraph "Begin: while len(futures) > (1 if get_waiter is not None else 0)"
AE[/"Begin: while len(futures) > (1 if get_waiter is not None else 0)"\];
AF[\"End: while len(futures) > (1 if get_waiter is not None else 0)"/];
AG["(done, inflight) = concurrent.futures.wait(futures, return_when=concurrent.futures.FIRST_COMPLETED, timeout=max(0, end_time - time.monotonic()) if end_time else None)"];
AH{"if: not done ?"};
AI["break"];
AP{"if: _should_stop_others(done) ?"};
AQ["break"];
AR["(yield)"];
subgraph "Begin: for fut in done"
AJ[/"Begin: for fut in done"\];
AK[\"End: for fut in done"/];
AL["task = futures.pop(fut)"];
AM{"if: task is None ?"};
AN{"if: inflight and get_waiter is not None ?"};
AO["futures[get_waiter()] = None"];
end
end
A --> C;
C --> D;
D --> E;
E --> F;
F -->|"T"| G;
I --> L;
L -->|"T"| M;
M --> N;
N -->|"T"| O;
O --> P;
P --> Q;
N -->|"F"| R;
R -->|"T"| S;
Q --> T;
R -->|"F"| T;
L -->|"F"| T;
T -->|"T"| U;
T -->|"F"| V;
V --> W;
F -->|"F"| W;
W -->|"T"| X;
Z --> AD;
AF --> AS;
AS --> AT;
AT --> AU;
AU --> B;
G --> H;
H --> J;
J --> K;
K --> I;
X --> Y;
W -->|"F"| Y;
Y --> AA;
AA -->|"T"| AB;
AB --> AC;
AC --> Z;
AA -->|"F"| Z;
AD --> AE;
AE --> AG;
AG --> AH;
AH -->|"T"| AI;
AI --> AF;
AK --> AP;
AP -->|"T"| AQ;
AQ --> AF;
AP -->|"F"| AR;
AR --> AF;
AH -->|"F"| AJ;
AJ --> AL;
AL --> AM;
AM -->|"T"| AN;
AN -->|"T"| AO;
AO --> AK;
AN -->|"F"| AK;
AM -->|"F"| AK;
```

## `PregelRunner.commit`

```mermaid
flowchart TD;
A("Begin: PregelRunner.commit");
B("End: PregelRunner.commit");
C{"if: isinstance(exception, asyncio.CancelledError) ?"};
D["task.writes.append((ERROR, exception))"];
E["self.put_writes()(task.id, task.writes)"];
F{"if: exception ?"};
G{"if: isinstance(exception, GraphInterrupt) ?"};
H{"if: exception.args[0] ?"};
I["writes = [(INTERRUPT, exception.args[0])]"];
J{"if: (resumes := [w for w in task.writes if w[0] == RESUME]) ?"};
K["writes.extend(resumes)"];
L["self.put_writes()(task.id, writes)"];
M{"if: isinstance(exception, GraphBubbleUp) ?"};
N("raise exception");
O["self.put_writes()(task.id, [(ERROR, exception)])"];
P{"if: self.node_finished and (task.config is None or TAG_HIDDEN not in task.config.get('tags', [])) ?"};
Q["self.node_finished(task.name)"];
R{"if: not task.writes ?"};
S["task.writes.append((NO_WRITES, None))"];
T["self.put_writes()(task.id, task.writes)"];
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| F;
F -->|"T"| G;
G -->|"T"| H;
H -->|"T"| I;
I --> J;
J -->|"T"| K;
K --> L;
J -->|"F"| L;
G -->|"F"| M;
M -->|"T"| N;
M -->|"F"| O;
F -->|"F"| P;
P -->|"T"| Q;
Q --> R;
P -->|"F"| R;
R -->|"T"| S;
S --> T;
R -->|"F"| T;
E --> B;
L --> B;
H -->|"F"| B;
N --> B;
O --> B;
T --> B;
```

## `_should_stop_others`

```mermaid
flowchart TD;
A("Begin: _should_stop_others");
B("End: _should_stop_others");
C["'Check if any task failed, if so, cancel all other tasks.\n    GraphInterrupts are not considered failures.'"];
K("return: False");
subgraph "Begin: for fut in done"
D[/"Begin: for fut in done"\];
E[\"End: for fut in done"/];
F{"if: fut.cancelled() ?"};
G["continue"];
H{"if: (exc := fut.exception()) ?"};
I{"if: not isinstance(exc, GraphBubbleUp) ?"};
J("return: True");
end
A --> C;
E --> K;
K --> B;
C --> D;
D --> F;
F -->|"T"| G;
G --> D;
F -->|"F"| H;
H -->|"T"| I;
I -->|"T"| J;
G --> E;
J --> E;
I -->|"F"| E;
H -->|"F"| E;
```

## `_exception`

```mermaid
flowchart TD;
A("Begin: _exception");
B("End: _exception");
C["'Return the exception from a future, without raising CancelledError.'"];
D{"if: fut.cancelled() ?"};
E{"if: isinstance(fut, asyncio.Future) ?"};
F("return: asyncio.CancelledError()");
G("return: concurrent.futures.CancelledError()");
H("return: fut.exception()");
A --> C;
C --> D;
D -->|"T"| E;
E -->|"T"| F;
E -->|"F"| G;
D -->|"F"| H;
F --> B;
G --> B;
H --> B;
```

## `_panic_or_proceed`

```mermaid
flowchart TD;
A("Begin: _panic_or_proceed");
B("End: _panic_or_proceed");
C["'Cancel remaining tasks if any failed, re-raise exception if panic is True.'"];
D["done: set[Union[concurrent.futures.Future[Any], asyncio.Future[Any]]] = set()"];
E["inflight: set[Union[concurrent.futures.Future[Any], asyncio.Future[Any]]] = set()"];
M["interrupts: list[GraphInterrupt] = []"];
X{"if: interrupts ?"};
Y("raise GraphInterrupt(tuple(i for exc in interrupts for i in exc.args[0]))");
Z{"if: inflight ?"};
AD("raise timeout_exc_cls('Timed out')");
subgraph "Begin: for fut in futs"
F[/"Begin: for fut in futs"\];
G[\"End: for fut in futs"/];
H{"if: fut.cancelled() ?"};
I["continue"];
J{"if: fut.done() ?"};
K["done.add(fut)"];
L["inflight.add(fut)"];
end
subgraph "Begin: while done"
N[/"Begin: while done"\];
O[\"End: while done"/];
P{"if: (exc := _exception(done.pop())) ?"};
T{"if: panic ?"};
U{"if: isinstance(exc, GraphInterrupt) ?"};
V["interrupts.append(exc)"];
W("raise exc");
subgraph "Begin: while inflight"
Q[/"Begin: while inflight"\];
R[\"End: while inflight"/];
S["inflight.pop().cancel()"];
end
end
subgraph "Begin: while inflight"
AA[/"Begin: while inflight"\];
AB[\"End: while inflight"/];
AC["inflight.pop().cancel()"];
end
A --> C;
C --> D;
D --> E;
G --> M;
O --> X;
X -->|"T"| Y;
X -->|"F"| Z;
AB --> AD;
AD --> B;
Z -->|"F"| B;
E --> F;
F --> H;
H -->|"T"| I;
I --> F;
H -->|"F"| J;
J -->|"T"| K;
J -->|"F"| L;
I --> G;
K --> G;
L --> G;
M --> N;
N --> P;
R --> T;
T -->|"T"| U;
U -->|"T"| V;
U -->|"F"| W;
V --> O;
W --> O;
T -->|"F"| O;
P -->|"F"| O;
P -->|"T"| Q;
Q --> S;
S --> R;
Z -->|"T"| AA;
AA --> AC;
AC --> AB;
```

## `_call`

```mermaid
flowchart TD;
A("Begin: _call");
B("End: _call");
C{"if: asyncio.iscoroutinefunction(func) ?"};
D("raise RuntimeError('In an sync context async tasks cannot be called')");
E["fut: Optional[concurrent.futures.Future] = None"];
F["scratchpad: PregelScratchpad = task().config[CONF][CONFIG_KEY_SCRATCHPAD]"];
G{"if: (next_task := schedule_task()(task(), scratchpad.call_counter(), Call(func, input, retry=retry, callbacks=callbacks))) ?"};
H{"if: (fut := next((f for f, t in futures().items() if t is not None and t == next_task.id), None)) ?"};
I{"if: next_task.writes ?"};
J["fut = concurrent.futures.Future()"];
K["ret = next((v for c, v in next_task.writes if c == RETURN), MISSING)"];
L{"if: ret is not MISSING ?"};
M["fut.set_result(ret)"];
N{"if: (exc := next((v for c, v in next_task.writes if c == ERROR), None)) ?"};
O["fut.set_exception(exc if isinstance(exc, BaseException) else Exception(exc))"];
P["fut.set_result(None)"];
Q["fut = submit()(run_with_retry, next_task, retry, configurable={CONFIG_KEY_CALL: partial(_call, weakref.ref(next_task), futures=futures, retry=retry, callbacks=callbacks, schedule_task=schedule_task, submit=submit, reraise=reraise)}, __reraise_on_exit__=reraise, __next_tick__=True)"];
R["futures()[fut] = next_task"];
S["fut = cast(Union[asyncio.Future, concurrent.futures.Future], fut)"];
T("return: chain_future(fut, concurrent.futures.Future())");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> F;
F --> G;
G -->|"T"| H;
H -->|"F"| I;
I -->|"T"| J;
J --> K;
K --> L;
L -->|"T"| M;
L -->|"F"| N;
N -->|"T"| O;
N -->|"F"| P;
I -->|"F"| Q;
Q --> R;
H -->|"T"| S;
M --> S;
O --> S;
P --> S;
R --> S;
G -->|"F"| S;
S --> T;
T --> B;
```

## `_acall`

```mermaid
flowchart TD;
A("Begin: _acall");
B("End: _acall");
C["fut: Optional[asyncio.Future] = None"];
D["scratchpad: PregelScratchpad = task().config[CONF][CONFIG_KEY_SCRATCHPAD]"];
E{"if: (next_task := schedule_task()(task(), scratchpad.call_counter(), Call(func, input, retry=retry, callbacks=callbacks))) ?"};
F{"if: (fut := next((f for f, t in futures().items() if t is not None and t == next_task.id), None)) ?"};
G{"if: next_task.writes ?"};
H["fut = asyncio.Future(loop=loop)"];
I["ret = next((v for c, v in next_task.writes if c == RETURN), MISSING)"];
J{"if: ret is not MISSING ?"};
K["fut.set_result(ret)"];
L{"if: (exc := next((v for c, v in next_task.writes if c == ERROR), None)) ?"};
M["fut.set_exception(exc if isinstance(exc, BaseException) else Exception(exc))"];
N["fut.set_result(None)"];
O["futures()[fut] = next_task"];
P["fut = cast(asyncio.Future, submit()(arun_with_retry, next_task, retry, stream=stream, configurable={CONFIG_KEY_CALL: partial(_acall, weakref.ref(next_task), stream=stream, futures=futures, schedule_task=schedule_task, submit=submit, loop=loop, reraise=reraise)}, __name__=task().name, __cancel_on_exit__=True, __reraise_on_exit__=reraise, __next_tick__=True))"];
Q["futures()[fut] = next_task"];
R["fut = cast(Union[asyncio.Future, concurrent.futures.Future], fut)"];
V{"except RuntimeError ?"};
W["in_async = False"];
X{"if: in_async ?"};
Y{"if: isinstance(fut, asyncio.Task) ?"};
Z["sfut: Union[asyncio.Future[Any], concurrent.futures.Future[Any]] = asyncio.Future(loop=loop)"];
AA["loop.call_soon_threadsafe(chain_future, fut, sfut)"];
AB("return: sfut");
AC("return: fut");
AD["sfut = concurrent.futures.Future()"];
AE["loop.call_soon_threadsafe(chain_future, fut, sfut)"];
AF("return: sfut");
subgraph "Begin: try"
S[/"Begin: try"\];
T[\"End: try"/];
U["in_async = asyncio.current_task() is not None"];
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F -->|"F"| G;
G -->|"T"| H;
H --> I;
I --> J;
J -->|"T"| K;
J -->|"F"| L;
L -->|"T"| M;
L -->|"F"| N;
K --> O;
M --> O;
N --> O;
G -->|"F"| P;
P --> Q;
F -->|"T"| R;
O --> R;
Q --> R;
E -->|"F"| R;
T --> V;
V -->|"T"| W;
W --> X;
V -->|"F"| X;
X -->|"T"| Y;
Y -->|"T"| Z;
Z --> AA;
AA --> AB;
Y -->|"F"| AC;
X -->|"F"| AD;
AD --> AE;
AE --> AF;
AB --> B;
AC --> B;
AF --> B;
R --> S;
S --> U;
U --> T;
```

## `RemoteGraph.__init__`

```mermaid
flowchart TD;
A("Begin: RemoteGraph.__init__");
B("End: RemoteGraph.__init__");
C["'Specify `url`, `api_key`, and/or `headers` to create default sync and async clients.\n\n        If `client` or `sync_client` are provided, they will be used instead of the default clients.\n        See `LangGraphClient` and `SyncLangGraphClient` for details on the default clients. At least\n        one of `url`, `client`, or `sync_client` must be provided.\n\n        Args:\n            name: The name of the graph.\n            url: The URL of the remote API.\n            api_key: The API key to use for authentication. If not provided, it will be read from the environment (`LANGGRAPH_API_KEY`, `LANGSMITH_API_KEY`, or `LANGCHAIN_API_KEY`).\n            headers: Additional headers to include in the requests.\n            client: A `LangGraphClient` instance to use instead of creating a default client.\n            sync_client: A `SyncLangGraphClient` instance to use instead of creating a default client.\n            config: An optional `RunnableConfig` instance with additional configuration.\n        '"];
D["self.name = name"];
E["self.config = config"];
F{"if: client is None and url is not None ?"};
G["client = get_client(url=url, api_key=api_key, headers=headers)"];
H["self.client = client"];
I{"if: sync_client is None and url is not None ?"};
J["sync_client = get_sync_client(url=url, api_key=api_key, headers=headers)"];
K["self.sync_client = sync_client"];
A --> C;
C --> D;
D --> E;
E --> F;
F -->|"T"| G;
G --> H;
F -->|"F"| H;
H --> I;
I -->|"T"| J;
J --> K;
I -->|"F"| K;
K --> B;
```

## `RemoteGraph._validate_client`

```mermaid
flowchart TD;
A("Begin: RemoteGraph._validate_client");
B("End: RemoteGraph._validate_client");
C{"if: self.client is None ?"};
D("raise ValueError('Async client is not initialized: please provide `url` or `client` when initializing `RemoteGraph`.')");
E("return: self.client");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `RemoteGraph._validate_sync_client`

```mermaid
flowchart TD;
A("Begin: RemoteGraph._validate_sync_client");
B("End: RemoteGraph._validate_sync_client");
C{"if: self.sync_client is None ?"};
D("raise ValueError('Sync client is not initialized: please provide `url` or `sync_client` when initializing `RemoteGraph`.')");
E("return: self.sync_client");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `RemoteGraph.copy`

```mermaid
flowchart TD;
A("Begin: RemoteGraph.copy");
B("End: RemoteGraph.copy");
C["attrs = {**self.__dict__, **update}"];
D("return: self.__class__(attrs.pop('name'), **attrs)");
A --> C;
C --> D;
D --> B;
```

## `RemoteGraph.with_config`

```mermaid
flowchart TD;
A("Begin: RemoteGraph.with_config");
B("End: RemoteGraph.with_config");
C("return: self.copy({'config': merge_configs(self.config, config, cast(RunnableConfig, kwargs))})");
A --> C;
C --> B;
```

## `RemoteGraph._get_drawable_nodes`

```mermaid
flowchart TD;
A("Begin: RemoteGraph._get_drawable_nodes");
B("End: RemoteGraph._get_drawable_nodes");
C["nodes = {}"];
N("return: nodes");
subgraph "Begin: for node in graph['nodes']"
D[/"Begin: for node in graph['nodes']"\];
E[\"End: for node in graph['nodes']"/];
F["node_id = str(node['id'])"];
G["node_data = node.get('data', {})"];
H["node_name = node.get('name')"];
I{"if: node_name is None ?"};
J{"if: isinstance(node_data, dict) ?"};
K["node_name = node_data.get('name', node_id)"];
L["node_name = node_id"];
M["nodes[node_id] = DrawableNode(id=node_id, name=node_name, data=node_data, metadata=node.get('metadata'))"];
end
A --> C;
E --> N;
N --> B;
C --> D;
D --> F;
F --> G;
G --> H;
H --> I;
I -->|"T"| J;
J -->|"T"| K;
J -->|"F"| L;
K --> M;
L --> M;
I -->|"F"| M;
M --> E;
```

## `RemoteGraph.get_graph`

```mermaid
flowchart TD;
A("Begin: RemoteGraph.get_graph");
B("End: RemoteGraph.get_graph");
C["'Get graph by graph name.\n\n        This method calls `GET /assistants/{assistant_id}/graph`.\n\n        Args:\n            config: This parameter is not used.\n            xray: Include graph representation of subgraphs. If an integer\n                value is provided, only subgraphs with a depth less than or\n                equal to the value will be included.\n\n        Returns:\n            The graph information for the assistant in JSON format.\n        '"];
D["sync_client = self._validate_sync_client()"];
E["graph = sync_client.assistants.get_graph(assistant_id=self.name, xray=xray)"];
F("return: DrawableGraph(nodes=self._get_drawable_nodes(graph), edges=[DrawableEdge(**edge) for edge in graph['edges']])");
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `RemoteGraph._create_state_snapshot`

```mermaid
flowchart TD;
A("Begin: RemoteGraph._create_state_snapshot");
B("End: RemoteGraph._create_state_snapshot");
C["tasks = []"];
K("return: StateSnapshot(values=state['values'], next=tuple(state['next']) if state['next'] else tuple(), config={'configurable': {'thread_id': state['checkpoint']['thread_id'], 'checkpoint_ns': state['checkpoint']['checkpoint_ns'], 'checkpoint_id': state['checkpoint']['checkpoint_id'], 'checkpoint_map': state['checkpoint'].get('checkpoint_map', {})}}, metadata=CheckpointMetadata(**state['metadata']), created_at=state['created_at'], parent_config={'configurable': {'thread_id': state['parent_checkpoint']['thread_id'], 'checkpoint_ns': state['parent_checkpoint']['checkpoint_ns'], 'checkpoint_id': state['parent_checkpoint']['checkpoint_id'], 'checkpoint_map': state['parent_checkpoint'].get('checkpoint_map', {})}} if state['parent_checkpoint'] else None, tasks=tuple(tasks))");
subgraph "Begin: for task in state['tasks']"
D[/"Begin: for task in state['tasks']"\];
E[\"End: for task in state['tasks']"/];
F["interrupts = []"];
J["tasks.append(PregelTask(id=task['id'], name=task['name'], path=tuple(), error=Exception(task['error']) if task['error'] else None, interrupts=tuple(interrupts), state=self._create_state_snapshot(task['state']) if task['state'] else cast(RunnableConfig, {'configurable': task['checkpoint']}) if task['checkpoint'] else None, result=task.get('result')))"];
subgraph "Begin: for interrupt in task['interrupts']"
G[/"Begin: for interrupt in task['interrupts']"\];
H[\"End: for interrupt in task['interrupts']"/];
I["interrupts.append(Interrupt(**interrupt))"];
end
end
A --> C;
E --> K;
K --> B;
C --> D;
D --> F;
H --> J;
J --> E;
F --> G;
G --> I;
I --> H;
```

## `RemoteGraph._get_checkpoint`

```mermaid
flowchart TD;
A("Begin: RemoteGraph._get_checkpoint");
B("End: RemoteGraph._get_checkpoint");
C{"if: config is None ?"};
D("return: None");
E["checkpoint = {}"];
F{"if: 'thread_id' in config['configurable'] ?"};
G["checkpoint['thread_id'] = config['configurable']['thread_id']"];
H{"if: 'checkpoint_ns' in config['configurable'] ?"};
I["checkpoint['checkpoint_ns'] = config['configurable']['checkpoint_ns']"];
J{"if: 'checkpoint_id' in config['configurable'] ?"};
K["checkpoint['checkpoint_id'] = config['configurable']['checkpoint_id']"];
L{"if: 'checkpoint_map' in config['configurable'] ?"};
M["checkpoint['checkpoint_map'] = config['configurable']['checkpoint_map']"];
N("return: checkpoint if checkpoint else None");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> F;
F -->|"T"| G;
G --> H;
F -->|"F"| H;
H -->|"T"| I;
I --> J;
H -->|"F"| J;
J -->|"T"| K;
K --> L;
J -->|"F"| L;
L -->|"T"| M;
M --> N;
L -->|"F"| N;
N --> B;
```

## `RemoteGraph._get_config`

```mermaid
flowchart TD;
A("Begin: RemoteGraph._get_config");
B("End: RemoteGraph._get_config");
C("return: {'configurable': {'thread_id': checkpoint['thread_id'], 'checkpoint_ns': checkpoint['checkpoint_ns'], 'checkpoint_id': checkpoint['checkpoint_id'], 'checkpoint_map': checkpoint.get('checkpoint_map', {})}}");
A --> C;
C --> B;
```

## `RemoteGraph._sanitize_config`

```mermaid
flowchart TD;
A("Begin: RemoteGraph._sanitize_config");
B("End: RemoteGraph._sanitize_config");
C["reserved_configurable_keys = frozenset(['callbacks', 'checkpoint_map', 'checkpoint_id', 'checkpoint_ns'])"];
D["'Remove non-JSON serializable fields from the given object.'"];
E{"if: isinstance(obj, dict) ?"};
F("return: {k: _sanitize_obj(v) for k, v in obj.items()}");
G{"if: isinstance(obj, list) ?"};
H("return: [_sanitize_obj(v) for v in obj]");
M{"except orjson.JSONEncodeError ?"};
N("return: None");
O["config = _sanitize_obj(config)"];
P["new_configurable = {k: v for k, v in config['configurable'].items() if k not in reserved_configurable_keys and not k.startswith('__pregel_')}"];
Q["sanitized: RunnableConfig = {'tags': config.get('tags') or [], 'metadata': config.get('metadata') or {}, 'configurable': new_configurable}"];
R{"if: 'recursion_limit' in config ?"};
S["sanitized['recursion_limit'] = config['recursion_limit']"];
T("return: sanitized");
subgraph "Begin: try"
I[/"Begin: try"\];
J[\"End: try"/];
K["orjson.dumps(obj)"];
L("return: obj");
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
J --> M;
M -->|"T"| N;
M -->|"F"| O;
O --> P;
P --> Q;
Q --> R;
R -->|"T"| S;
S --> T;
R -->|"F"| T;
T --> B;
G -->|"F"| I;
I --> K;
K --> L;
L --> J;
```

## `RemoteGraph._sanitize_config._sanitize_obj`

```mermaid
flowchart TD;
A("Begin: RemoteGraph._sanitize_config._sanitize_obj");
B("End: RemoteGraph._sanitize_config._sanitize_obj");
C["'Remove non-JSON serializable fields from the given object.'"];
D{"if: isinstance(obj, dict) ?"};
E("return: {k: _sanitize_obj(v) for k, v in obj.items()}");
F{"if: isinstance(obj, list) ?"};
G("return: [_sanitize_obj(v) for v in obj]");
L{"except orjson.JSONEncodeError ?"};
M("return: None");
subgraph "Begin: try"
H[/"Begin: try"\];
I[\"End: try"/];
J["orjson.dumps(obj)"];
K("return: obj");
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
I --> L;
L -->|"T"| M;
E --> B;
G --> B;
M --> B;
L -->|"F"| B;
F -->|"F"| H;
H --> J;
J --> K;
K --> I;
```

## `RemoteGraph.get_state`

```mermaid
flowchart TD;
A("Begin: RemoteGraph.get_state");
B("End: RemoteGraph.get_state");
C["'Get the state of a thread.\n\n        This method calls `POST /threads/{thread_id}/state/checkpoint` if a\n        checkpoint is specified in the config or `GET /threads/{thread_id}/state`\n        if no checkpoint is specified.\n\n        Args:\n            config: A `RunnableConfig` that includes `thread_id` in the\n                `configurable` field.\n            subgraphs: Include subgraphs in the state.\n\n        Returns:\n            The latest state of the thread.\n        '"];
D["sync_client = self._validate_sync_client()"];
E["merged_config = merge_configs(self.config, config)"];
F["state = sync_client.threads.get_state(thread_id=merged_config['configurable']['thread_id'], checkpoint=self._get_checkpoint(merged_config), subgraphs=subgraphs)"];
G("return: self._create_state_snapshot(state)");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `RemoteGraph.get_state_history`

```mermaid
flowchart TD;
A("Begin: RemoteGraph.get_state_history");
B("End: RemoteGraph.get_state_history");
C["'Get the state history of a thread.\n\n        This method calls `POST /threads/{thread_id}/history`.\n\n        Args:\n            config: A `RunnableConfig` that includes `thread_id` in the\n                `configurable` field.\n            filter: Metadata to filter on.\n            before: A `RunnableConfig` that includes checkpoint metadata.\n            limit: Max number of states to return.\n\n        Returns:\n            States of the thread.\n        '"];
D["sync_client = self._validate_sync_client()"];
E["merged_config = merge_configs(self.config, config)"];
F["states = sync_client.threads.get_history(thread_id=merged_config['configurable']['thread_id'], limit=limit if limit else 10, before=self._get_checkpoint(before), metadata=filter, checkpoint=self._get_checkpoint(merged_config))"];
subgraph "Begin: for state in states"
G[/"Begin: for state in states"\];
H[\"End: for state in states"/];
I["(yield self._create_state_snapshot(state))"];
end
A --> C;
C --> D;
D --> E;
E --> F;
H --> B;
F --> G;
G --> I;
I --> H;
```

## `RemoteGraph.bulk_update_state`

```mermaid
flowchart TD;
A("Begin: RemoteGraph.bulk_update_state");
B("End: RemoteGraph.bulk_update_state");
C("raise NotImplementedError");
A --> C;
C --> B;
```

## `RemoteGraph.update_state`

```mermaid
flowchart TD;
A("Begin: RemoteGraph.update_state");
B("End: RemoteGraph.update_state");
C["'Update the state of a thread.\n\n        This method calls `POST /threads/{thread_id}/state`.\n\n        Args:\n            config: A `RunnableConfig` that includes `thread_id` in the\n                `configurable` field.\n            values: Values to update to the state.\n            as_node: Update the state as if this node had just executed.\n\n        Returns:\n            `RunnableConfig` for the updated thread.\n        '"];
D["sync_client = self._validate_sync_client()"];
E["merged_config = merge_configs(self.config, config)"];
F["response: dict = sync_client.threads.update_state(thread_id=merged_config['configurable']['thread_id'], values=values, as_node=as_node, checkpoint=self._get_checkpoint(merged_config))"];
G("return: self._get_config(response['checkpoint'])");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `RemoteGraph._get_stream_modes`

```mermaid
flowchart TD;
A("Begin: RemoteGraph._get_stream_modes");
B("End: RemoteGraph._get_stream_modes");
C["Return a tuple of the final list of stream modes sent to the\n        remote graph and a boolean flag indicating if stream mode 'updates'\n        was present in the original list of stream modes.\n\n        'updates' mode is added to the list of stream modes so that interrupts\n        can be detected in the remote graph.\n        "];
D["updated_stream_modes: list[StreamModeSDK] = []"];
E["req_single = True"];
F{"if: stream_mode ?"};
G{"if: isinstance(stream_mode, str) ?"};
H["updated_stream_modes.append(stream_mode)"];
I["req_single = False"];
J["updated_stream_modes.extend(stream_mode)"];
K["updated_stream_modes.append(default)"];
L["requested_stream_modes = updated_stream_modes.copy()"];
M["stream: Optional[StreamProtocol] = (config or {}).get(CONF, {}).get(CONFIG_KEY_STREAM)"];
N{"if: stream ?"};
O["updated_stream_modes.extend(stream.modes)"];
P{"if: 'messages' in updated_stream_modes ?"};
Q["updated_stream_modes.remove('messages')"];
R["updated_stream_modes.append('messages-tuple')"];
S{"if: 'messages-tuple' in requested_stream_modes ?"};
T["requested_stream_modes.remove('messages-tuple')"];
U["requested_stream_modes.append('messages')"];
V{"if: 'updates' not in updated_stream_modes ?"};
W["updated_stream_modes.append('updates')"];
X{"if: 'events' in updated_stream_modes ?"};
Y["updated_stream_modes.remove('events')"];
Z("return: (updated_stream_modes, requested_stream_modes, req_single, stream)");
A --> C;
C --> D;
D --> E;
E --> F;
F -->|"T"| G;
G -->|"T"| H;
G -->|"F"| I;
I --> J;
F -->|"F"| K;
H --> L;
J --> L;
K --> L;
L --> M;
M --> N;
N -->|"T"| O;
O --> P;
N -->|"F"| P;
P -->|"T"| Q;
Q --> R;
R --> S;
P -->|"F"| S;
S -->|"T"| T;
T --> U;
U --> V;
S -->|"F"| V;
V -->|"T"| W;
W --> X;
V -->|"F"| X;
X -->|"T"| Y;
Y --> Z;
X -->|"F"| Z;
Z --> B;
```

## `RemoteGraph.stream`

```mermaid
flowchart TD;
A("Begin: RemoteGraph.stream");
B("End: RemoteGraph.stream");
C["'Create a run and stream the results.\n\n        This method calls `POST /threads/{thread_id}/runs/stream` if a `thread_id`\n        is speciffed in the `configurable` field of the config or\n        `POST /runs/stream` otherwise.\n\n        Args:\n            input: Input to the graph.\n            config: A `RunnableConfig` for graph invocation.\n            stream_mode: Stream mode(s) to use.\n            interrupt_before: Interrupt the graph before these nodes.\n            interrupt_after: Interrupt the graph after these nodes.\n            subgraphs: Stream from subgraphs.\n            **kwargs: Additional params to pass to client.runs.stream.\n\n        Yields:\n            The output of the graph.\n        '"];
D["sync_client = self._validate_sync_client()"];
E["merged_config = merge_configs(self.config, config)"];
F["sanitized_config = self._sanitize_config(merged_config)"];
G["(stream_modes, requested, req_single, stream) = self._get_stream_modes(stream_mode, config)"];
H{"if: isinstance(input, Command) ?"};
I["command: Optional[CommandSDK] = cast(CommandSDK, asdict(input))"];
J["input = None"];
K["command = None"];
subgraph "Begin: for chunk in sync_client.runs.stream(thread_id=sanitized_config['configurable'].get('thread_id'), assistant_id=self.name, input=input, command=command, config=sanitized_config, stream_mode=stream_modes, interrupt_before=interrupt_before, interrupt_after=interrupt_after, stream_subgraphs=subgraphs or stream is not None, if_not_exists='create', **kwargs)"
L[/"Begin: for chunk in sync_client.runs.stream(thread_id=sanitized_config['configurable'].get('thread_id'), assistant_id=self.name, input=input, command=command, config=sanitized_config, stream_mode=stream_modes, interrupt_before=interrupt_before, interrupt_after=interrupt_after, stream_subgraphs=subgraphs or stream is not None, if_not_exists='create', **kwargs)"\];
M[\"End: for chunk in sync_client.runs.stream(thread_id=sanitized_config['configurable'].get('thread_id'), assistant_id=self.name, input=input, command=command, config=sanitized_config, stream_mode=stream_modes, interrupt_before=interrupt_before, interrupt_after=interrupt_after, stream_subgraphs=subgraphs or stream is not None, if_not_exists='create', **kwargs)"/];
N{"if: NS_SEP in chunk.event ?"};
O["(mode, ns_) = chunk.event.split(NS_SEP, 1)"];
P["ns = tuple(ns_.split(NS_SEP))"];
Q["(mode, ns) = (chunk.event, ())"];
R{"if: (caller_ns := (config or {}).get(CONF, {}).get(CONFIG_KEY_CHECKPOINT_NS)) ?"};
S["caller_ns = tuple(caller_ns.split(NS_SEP))"];
T["ns = caller_ns + ns"];
U{"if: stream is not None and mode in stream.modes ?"};
V["stream((ns, mode, chunk.data))"];
W{"if: chunk.event.startswith('updates') ?"};
X{"if: isinstance(chunk.data, dict) and INTERRUPT in chunk.data ?"};
Y("raise GraphInterrupt(chunk.data[INTERRUPT])");
Z{"if: chunk.event.startswith('error') ?"};
AA("raise RemoteException(chunk.data)");
AB{"if: mode not in requested ?"};
AC["continue"];
AD{"if: subgraphs ?"};
AE{"if: NS_SEP in chunk.event ?"};
AF["(mode, ns_) = chunk.event.split(NS_SEP, 1)"];
AG["ns = tuple(ns_.split(NS_SEP))"];
AH["(mode, ns) = (chunk.event, ())"];
AI{"if: req_single ?"};
AJ["(yield (ns, chunk.data))"];
AK["(yield (ns, mode, chunk.data))"];
AL{"if: req_single ?"};
AM["(yield chunk.data)"];
AN["(yield chunk)"];
end
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> H;
H -->|"T"| I;
I --> J;
H -->|"F"| K;
M --> B;
J --> L;
K --> L;
L --> N;
N -->|"T"| O;
O --> P;
N -->|"F"| Q;
P --> R;
Q --> R;
R -->|"T"| S;
S --> T;
T --> U;
R -->|"F"| U;
U -->|"T"| V;
V --> W;
U -->|"F"| W;
W -->|"T"| X;
X -->|"T"| Y;
W -->|"F"| Z;
Z -->|"T"| AA;
X -->|"F"| AB;
Z -->|"F"| AB;
AB -->|"T"| AC;
AC --> L;
AB -->|"F"| AD;
AD -->|"T"| AE;
AE -->|"T"| AF;
AF --> AG;
AE -->|"F"| AH;
AG --> AI;
AH --> AI;
AI -->|"T"| AJ;
AI -->|"F"| AK;
AD -->|"F"| AL;
AL -->|"T"| AM;
AL -->|"F"| AN;
AJ --> M;
AK --> M;
AM --> M;
AN --> M;
```

## `RemoteGraph.invoke`

```mermaid
flowchart TD;
A("Begin: RemoteGraph.invoke");
B("End: RemoteGraph.invoke");
C["'Create a run, wait until it finishes and return the final state.\n\n        Args:\n            input: Input to the graph.\n            config: A `RunnableConfig` for graph invocation.\n            interrupt_before: Interrupt the graph before these nodes.\n            interrupt_after: Interrupt the graph after these nodes.\n            **kwargs: Additional params to pass to RemoteGraph.stream.\n\n        Returns:\n            The output of the graph.\n        '"];
I{"except UnboundLocalError ?"};
J("return: None");
subgraph "Begin: for chunk in self.stream(input, config=config, interrupt_before=interrupt_before, interrupt_after=interrupt_after, stream_mode='values', **kwargs)"
D[/"Begin: for chunk in self.stream(input, config=config, interrupt_before=interrupt_before, interrupt_after=interrupt_after, stream_mode='values', **kwargs)"\];
E[\"End: for chunk in self.stream(input, config=config, interrupt_before=interrupt_before, interrupt_after=interrupt_after, stream_mode='values', **kwargs)"/];
end
subgraph "Begin: try"
F[/"Begin: try"\];
G[\"End: try"/];
H("return: chunk");
end
A --> C;
G --> I;
I -->|"T"| J;
J --> B;
I -->|"F"| B;
C --> D;
D --> E;
E --> F;
F --> H;
H --> G;
```

## `_getattribute`

```mermaid
flowchart TD;
A("Begin: _getattribute");
B("End: _getattribute");
M("return: (obj, parent)");
subgraph "Begin: for subpath in name.split('.')"
C[/"Begin: for subpath in name.split('.')"\];
D[\"End: for subpath in name.split('.')"/];
E{"if: subpath == '<locals>' ?"};
F("raise AttributeError("Can't get local attribute {!r} on {!r}".format(name, obj))");
K{"except AttributeError ?"};
L("raise AttributeError("Can't get attribute {!r} on {!r}".format(name, obj))");
subgraph "Begin: try"
G[/"Begin: try"\];
H[\"End: try"/];
I["parent = obj"];
J["obj = getattr(obj, subpath)"];
end
end
D --> M;
M --> B;
A --> C;
C --> E;
E -->|"T"| F;
H --> K;
K -->|"T"| L;
L --> D;
K -->|"F"| D;
E -->|"F"| G;
G --> I;
I --> J;
J --> H;
```

## `_whichmodule`

```mermaid
flowchart TD;
A("Begin: _whichmodule");
B("End: _whichmodule");
C["Find the module an object belongs to.\n\n    This function differs from ``pickle.whichmodule`` in two ways:\n    - it does not mangle the cases where obj's module is __main__ and obj was\n      not found in any module.\n    - Errors arising during module introspection are ignored, as those errors\n      are considered unwanted side effects.\n    "];
D["module_name = getattr(obj, '__module__', None)"];
E{"if: module_name is not None ?"};
F("return: module_name");
P("return: None");
subgraph "Begin: for (module_name, module) in sys.modules.copy().items()"
G[/"Begin: for (module_name, module) in sys.modules.copy().items()"\];
H[\"End: for (module_name, module) in sys.modules.copy().items()"/];
I{"if: module_name == '__main__' or module_name == '__mp_main__' or module is None or not isinstance(module, types.ModuleType) ?"};
J["continue"];
O{"except Exception ?"};
subgraph "Begin: try"
K[/"Begin: try"\];
L[\"End: try"/];
M{"if: _getattribute(module, name)[0] is obj ?"};
N("return: module_name");
end
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
H --> P;
P --> B;
E -->|"F"| G;
G --> I;
I -->|"T"| J;
J --> G;
L --> O;
O -->|"T"| H;
O -->|"F"| H;
I -->|"F"| K;
K --> M;
M -->|"T"| N;
N --> L;
M -->|"F"| L;
```

## `_lookup_module_and_qualname`

```mermaid
flowchart TD;
A("Begin: _lookup_module_and_qualname");
B("End: _lookup_module_and_qualname");
C{"if: name is None ?"};
D["name = getattr(obj, '__qualname__', None)"];
E{"if: name is None ?"};
F["name = getattr(obj, '__name__', None)"];
G{"if: name is None ?"};
H("return: None");
I["module_name = _whichmodule(obj, name)"];
J{"if: module_name is None ?"};
K("return: None");
L{"if: module_name == '__main__' ?"};
M("return: None");
N["module = sys.modules.get(module_name, None)"];
O{"if: module is None ?"};
P("return: None");
T{"except AttributeError ?"};
U("return: None");
V{"if: obj2 is not obj ?"};
W("return: None");
X("return: (module, name)");
subgraph "Begin: try"
Q[/"Begin: try"\];
R[\"End: try"/];
S["(obj2, parent) = _getattribute(module, name)"];
end
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E -->|"T"| F;
F --> G;
E -->|"F"| G;
G -->|"T"| H;
G -->|"F"| I;
I --> J;
J -->|"T"| K;
J -->|"F"| L;
L -->|"T"| M;
L -->|"F"| N;
N --> O;
O -->|"T"| P;
R --> T;
T -->|"T"| U;
T -->|"F"| V;
V -->|"T"| W;
V -->|"F"| X;
X --> B;
O -->|"F"| Q;
Q --> S;
S --> R;
```

## `_explode_args_trace_inputs`

```mermaid
flowchart TD;
A("Begin: _explode_args_trace_inputs");
B("End: _explode_args_trace_inputs");
C["(args, kwargs) = input"];
D["bound = sig.bind_partial(*args, **kwargs)"];
E["bound.apply_defaults()"];
F["arguments = dict(bound.arguments)"];
G["arguments.pop('self', None)"];
H["arguments.pop('cls', None)"];
N("return: arguments");
subgraph "Begin: for (param_name, param) in sig.parameters.items()"
I[/"Begin: for (param_name, param) in sig.parameters.items()"\];
J[\"End: for (param_name, param) in sig.parameters.items()"/];
K{"if: param.kind == inspect.Parameter.VAR_KEYWORD ?"};
L{"if: param_name in arguments ?"};
M["arguments.update(arguments.pop(param_name))"];
end
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> H;
J --> N;
N --> B;
H --> I;
I --> K;
K -->|"T"| L;
L -->|"T"| M;
M --> J;
L -->|"F"| J;
K -->|"F"| J;
```

## `get_runnable_for_entrypoint`

```mermaid
flowchart TD;
A("Begin: get_runnable_for_entrypoint");
B("End: get_runnable_for_entrypoint");
C["key = (func, False)"];
D{"if: key in CACHE ?"};
E("return: CACHE[key]");
F{"if: is_async_callable(func) ?"};
G["run = RunnableCallable(None, func, name=func.__name__, trace=False, recurse=False)"];
H["afunc = functools.update_wrapper(functools.partial(run_in_executor, None, func), func)"];
I["run = RunnableCallable(func, afunc, name=func.__name__, trace=False, recurse=False)"];
J{"if: not _lookup_module_and_qualname(func) ?"};
K("return: run");
L("return: CACHE.setdefault(key, run)");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H --> I;
G --> J;
I --> J;
J -->|"T"| K;
J -->|"F"| L;
E --> B;
L --> B;
```

## `get_runnable_for_task`

```mermaid
flowchart TD;
A("Begin: get_runnable_for_task");
B("End: get_runnable_for_task");
C["key = (func, True)"];
D{"if: key in CACHE ?"};
E("return: CACHE[key]");
F{"if: hasattr(func, '__name__') ?"};
G["name = func.__name__"];
H{"if: hasattr(func, 'func') ?"};
I["name = func.func.__name__"];
J{"if: hasattr(func, '__class__') ?"};
K["name = func.__class__.__name__"];
L["name = str(func)"];
M{"if: is_async_callable(func) ?"};
N["run = RunnableCallable(None, func, explode_args=True, name=name, trace=False, recurse=False)"];
O["run = RunnableCallable(func, functools.wraps(func)(functools.partial(run_in_executor, None, func)), explode_args=True, name=name, trace=False, recurse=False)"];
P["seq = RunnableSeq(run, ChannelWrite([ChannelWriteEntry(RETURN)], tags=[TAG_HIDDEN]), name=name, trace_inputs=functools.partial(_explode_args_trace_inputs, inspect.signature(func)))"];
Q{"if: not _lookup_module_and_qualname(func) ?"};
R("return: seq");
S("return: CACHE.setdefault(key, seq)");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
H -->|"F"| J;
J -->|"T"| K;
J -->|"F"| L;
G --> M;
I --> M;
K --> M;
L --> M;
M -->|"T"| N;
M -->|"F"| O;
N --> P;
O --> P;
P --> Q;
Q -->|"T"| R;
Q -->|"F"| S;
E --> B;
S --> B;
```

## `SyncAsyncFuture.__await__`

```mermaid
flowchart TD;
A("Begin: SyncAsyncFuture.__await__");
B("End: SyncAsyncFuture.__await__");
C["(yield cast(T, ...))"];
A --> C;
C --> B;
```

## `call`

```mermaid
flowchart TD;
A("Begin: call");
B("End: call");
C["config = get_config()"];
D["impl = config[CONF][CONFIG_KEY_CALL]"];
E["fut = impl(func, (args, kwargs), retry=retry, callbacks=config['callbacks'])"];
F("return: fut");
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `validate_graph`

```mermaid
flowchart TD;
A("Begin: validate_graph");
B("End: validate_graph");
G["subscribed_channels = set[str]()"];
S{"if: isinstance(input_channels, str) ?"};
T{"if: input_channels not in channels ?"};
U("raise ValueError(f"Input channel '{input_channels}' not in known channels: '{repr(sorted(channels))[:100]}'")");
V{"if: input_channels not in subscribed_channels ?"};
W("raise ValueError(f'Input channel {input_channels} is not subscribed to by any node')");
AB{"if: all(chan not in subscribed_channels for chan in input_channels) ?"};
AC("raise ValueError(f'None of the input channels {input_channels} are subscribed to by any node')");
AD["all_output_channels = set[str]()"];
AE{"if: isinstance(output_channels, str) ?"};
AF["all_output_channels.add(output_channels)"];
AG["all_output_channels.update(output_channels)"];
AH{"if: isinstance(stream_channels, str) ?"};
AI["all_output_channels.add(stream_channels)"];
AJ{"if: stream_channels is not None ?"};
AK["all_output_channels.update(stream_channels)"];
AP{"if: interrupt_after_nodes != '*' ?"};
AU{"if: interrupt_before_nodes != '*' ?"};
subgraph "Begin: for chan in channels"
C[/"Begin: for chan in channels"\];
D[\"End: for chan in channels"/];
E{"if: chan in RESERVED ?"};
F("raise ValueError(f'Channel names {chan} are reserved')");
end
subgraph "Begin: for (name, node) in nodes.items()"
H[/"Begin: for (name, node) in nodes.items()"\];
I[\"End: for (name, node) in nodes.items()"/];
J{"if: name in RESERVED ?"};
K("raise ValueError(f'Node names {RESERVED} are reserved')");
L{"if: isinstance(node, PregelNode) ?"};
M["subscribed_channels.update(node.triggers)"];
N("raise TypeError(f'Invalid node type {type(node)}, expected Channel.subscribe_to()')");
end
subgraph "Begin: for chan in subscribed_channels"
O[/"Begin: for chan in subscribed_channels"\];
P[\"End: for chan in subscribed_channels"/];
Q{"if: chan not in channels ?"};
R("raise ValueError(f"Subscribed channel '{chan}' not in known channels: '{repr(sorted(channels))[:100]}'")");
end
subgraph "Begin: for chan in input_channels"
X[/"Begin: for chan in input_channels"\];
Y[\"End: for chan in input_channels"/];
Z{"if: chan not in channels ?"};
AA("raise ValueError(f"Input channel '{chan}' not in '{repr(sorted(channels))[:100]}'")");
end
subgraph "Begin: for chan in all_output_channels"
AL[/"Begin: for chan in all_output_channels"\];
AM[\"End: for chan in all_output_channels"/];
AN{"if: chan not in channels ?"};
AO("raise ValueError(f"Output channel '{chan}' not in known channels: '{repr(sorted(channels))[:100]}'")");
end
subgraph "Begin: for n in interrupt_after_nodes"
AQ[/"Begin: for n in interrupt_after_nodes"\];
AR[\"End: for n in interrupt_after_nodes"/];
AS{"if: n not in nodes ?"};
AT("raise ValueError(f'Node {n} not in nodes')");
end
subgraph "Begin: for n in interrupt_before_nodes"
AV[/"Begin: for n in interrupt_before_nodes"\];
AW[\"End: for n in interrupt_before_nodes"/];
AX{"if: n not in nodes ?"};
AY("raise ValueError(f'Node {n} not in nodes')");
end
D --> G;
P --> S;
S -->|"T"| T;
T -->|"T"| U;
T -->|"F"| V;
V -->|"T"| W;
Y --> AB;
AB -->|"T"| AC;
V -->|"F"| AD;
AB -->|"F"| AD;
AD --> AE;
AE -->|"T"| AF;
AE -->|"F"| AG;
AF --> AH;
AG --> AH;
AH -->|"T"| AI;
AH -->|"F"| AJ;
AJ -->|"T"| AK;
AM --> AP;
AR --> AU;
AP -->|"F"| AU;
AW --> B;
AU -->|"F"| B;
A --> C;
C --> E;
E -->|"T"| F;
F --> D;
E -->|"F"| D;
G --> H;
H --> J;
J -->|"T"| K;
J -->|"F"| L;
L -->|"T"| M;
L -->|"F"| N;
M --> I;
N --> I;
I --> O;
O --> Q;
Q -->|"T"| R;
R --> P;
Q -->|"F"| P;
S -->|"F"| X;
X --> Z;
Z -->|"T"| AA;
AA --> Y;
Z -->|"F"| Y;
AI --> AL;
AK --> AL;
AJ -->|"F"| AL;
AL --> AN;
AN -->|"T"| AO;
AO --> AM;
AN -->|"F"| AM;
AP -->|"T"| AQ;
AQ --> AS;
AS -->|"T"| AT;
AT --> AR;
AS -->|"F"| AR;
AU -->|"T"| AV;
AV --> AX;
AX -->|"T"| AY;
AY --> AW;
AX -->|"F"| AW;
```

## `validate_keys`

```mermaid
flowchart TD;
A("Begin: validate_keys");
B("End: validate_keys");
C{"if: isinstance(keys, str) ?"};
D{"if: keys not in channels ?"};
E("raise ValueError(f'Key {keys} not in channels')");
F{"if: keys is not None ?"};
subgraph "Begin: for chan in keys"
G[/"Begin: for chan in keys"\];
H[\"End: for chan in keys"/];
I{"if: chan not in channels ?"};
J("raise ValueError(f'Key {chan} not in channels')");
end
A --> C;
C -->|"T"| D;
D -->|"T"| E;
C -->|"F"| F;
E --> B;
D -->|"F"| B;
H --> B;
F -->|"F"| B;
F -->|"T"| G;
G --> I;
I -->|"T"| J;
J --> H;
I -->|"F"| H;
```

## `Submit.__call__`

```mermaid
flowchart TD;
A("Begin: Submit.__call__");
B("End: Submit.__call__");
C["..."];
A --> C;
C --> B;
```

## `BackgroundExecutor.__init__`

```mermaid
flowchart TD;
A("Begin: BackgroundExecutor.__init__");
B("End: BackgroundExecutor.__init__");
C["self.stack = ExitStack()"];
D["self.executor = self.stack.enter_context(get_executor_for_config(config))"];
E["self.tasks: dict[concurrent.futures.Future, tuple[bool, bool]] = {}"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `BackgroundExecutor.submit`

```mermaid
flowchart TD;
A("Begin: BackgroundExecutor.submit");
B("End: BackgroundExecutor.submit");
C["ctx = copy_context()"];
D{"if: __next_tick__ ?"};
E["task = cast(concurrent.futures.Future[T], self.executor.submit(next_tick, ctx.run, fn, *args, **kwargs))"];
F["task = self.executor.submit(ctx.run, fn, *args, **kwargs)"];
G["self.tasks[task] = (__cancel_on_exit__, __reraise_on_exit__)"];
H["task.add_done_callback(self.done)"];
I("return: task");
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

## `BackgroundExecutor.done`

```mermaid
flowchart TD;
A("Begin: BackgroundExecutor.done");
B("End: BackgroundExecutor.done");
C["Remove the task from the tasks dict when it's done."];
G{"except GraphBubbleUp ?"};
H["self.tasks.pop(task)"];
I{"except BaseException ?"};
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F["task.result()"];
end
A --> C;
E --> G;
G -->|"T"| H;
G -->|"F"| I;
H --> B;
I -->|"T"| B;
I -->|"F"| B;
C --> D;
D --> F;
F --> E;
```

## `BackgroundExecutor.__enter__`

```mermaid
flowchart TD;
A("Begin: BackgroundExecutor.__enter__");
B("End: BackgroundExecutor.__enter__");
C("return: self.submit");
A --> C;
C --> B;
```

## `BackgroundExecutor.__exit__`

```mermaid
flowchart TD;
A("Begin: BackgroundExecutor.__exit__");
B("End: BackgroundExecutor.__exit__");
C["tasks = self.tasks.copy()"];
H{"if: (pending := {t for t in tasks if not t.done()}) ?"};
I["concurrent.futures.wait(pending)"];
J["self.stack.__exit__(exc_type, exc_value, traceback)"];
K{"if: exc_type is None ?"};
subgraph "Begin: for (task, (cancel, _)) in tasks.items()"
D[/"Begin: for (task, (cancel, _)) in tasks.items()"\];
E[\"End: for (task, (cancel, _)) in tasks.items()"/];
F{"if: cancel ?"};
G["task.cancel()"];
end
subgraph "Begin: for (task, (_, reraise)) in tasks.items()"
L[/"Begin: for (task, (_, reraise)) in tasks.items()"\];
M[\"End: for (task, (_, reraise)) in tasks.items()"/];
N{"if: not reraise ?"};
O["continue"];
S{"except concurrent.futures.CancelledError ?"};
subgraph "Begin: try"
P[/"Begin: try"\];
Q[\"End: try"/];
R["task.result()"];
end
end
A --> C;
E --> H;
H -->|"T"| I;
I --> J;
H -->|"F"| J;
J --> K;
M --> B;
K -->|"F"| B;
C --> D;
D --> F;
F -->|"T"| G;
G --> E;
F -->|"F"| E;
K -->|"T"| L;
L --> N;
N -->|"T"| O;
O --> L;
Q --> S;
S -->|"T"| M;
S -->|"F"| M;
N -->|"F"| P;
P --> R;
R --> Q;
```

## `AsyncBackgroundExecutor.__init__`

```mermaid
flowchart TD;
A("Begin: AsyncBackgroundExecutor.__init__");
B("End: AsyncBackgroundExecutor.__init__");
C["self.tasks: dict[asyncio.Future, tuple[bool, bool]] = {}"];
D["self.sentinel = object()"];
E["self.loop = asyncio.get_running_loop()"];
F{"if: (max_concurrency := config.get('max_concurrency')) ?"};
G["self.semaphore: Optional[asyncio.Semaphore] = asyncio.Semaphore(max_concurrency)"];
H["self.semaphore = None"];
A --> C;
C --> D;
D --> E;
E --> F;
F -->|"T"| G;
F -->|"F"| H;
G --> B;
H --> B;
```

## `AsyncBackgroundExecutor.submit`

```mermaid
flowchart TD;
A("Begin: AsyncBackgroundExecutor.submit");
B("End: AsyncBackgroundExecutor.submit");
C["coro = cast(Coroutine[None, None, T], fn(*args, **kwargs))"];
D{"if: self.semaphore ?"};
E["coro = gated(self.semaphore, coro)"];
F{"if: CONTEXT_NOT_SUPPORTED ?"};
G["task = run_coroutine_threadsafe(coro, self.loop, name=__name__)"];
H["task = run_coroutine_threadsafe(coro, self.loop, name=__name__, context=copy_context())"];
I["self.tasks[task] = (__cancel_on_exit__, __reraise_on_exit__)"];
J["task.add_done_callback(self.done)"];
K("return: task");
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
G --> I;
H --> I;
I --> J;
J --> K;
K --> B;
```

## `AsyncBackgroundExecutor.done`

```mermaid
flowchart TD;
A("Begin: AsyncBackgroundExecutor.done");
B("End: AsyncBackgroundExecutor.done");
I{"except asyncio.CancelledError ?"};
J["self.tasks.pop(task)"];
subgraph "Begin: try"
C[/"Begin: try"\];
D[\"End: try"/];
E{"if: (exc := task.exception()) ?"};
F{"if: isinstance(exc, GraphBubbleUp) ?"};
G["self.tasks.pop(task)"];
H["self.tasks.pop(task)"];
end
D --> I;
I -->|"T"| J;
J --> B;
I -->|"F"| B;
A --> C;
C --> E;
E -->|"T"| F;
F -->|"T"| G;
E -->|"F"| H;
G --> D;
F -->|"F"| D;
H --> D;
```

## `next_tick`

```mermaid
flowchart TD;
A("Begin: next_tick");
B("End: next_tick");
C["'A function that yields control to other threads before running another function.'"];
D["time.sleep(0)"];
E("return: fn(*args, **kwargs)");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `StreamMessagesHandler.__init__`

```mermaid
flowchart TD;
A("Begin: StreamMessagesHandler.__init__");
B("End: StreamMessagesHandler.__init__");
C["self.stream = stream"];
D["self.metadata: dict[UUID, Meta] = {}"];
E["self.seen: set[Union[int, str]] = set()"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `StreamMessagesHandler._emit`

```mermaid
flowchart TD;
A("Begin: StreamMessagesHandler._emit");
B("End: StreamMessagesHandler._emit");
C{"if: dedupe and message.id in self.seen ?"};
D("return: ");
E{"if: message.id is None ?"};
F["message.id = str(uuid4())"];
G["self.seen.add(message.id)"];
H["self.stream((meta[0], 'messages', (message, meta[1])))"];
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
F --> G;
E -->|"F"| G;
G --> H;
D --> B;
H --> B;
```

## `StreamMessagesHandler.tap_output_aiter`

```mermaid
flowchart TD;
A("Begin: StreamMessagesHandler.tap_output_aiter");
B("End: StreamMessagesHandler.tap_output_aiter");
C("return: output");
A --> C;
C --> B;
```

## `StreamMessagesHandler.tap_output_iter`

```mermaid
flowchart TD;
A("Begin: StreamMessagesHandler.tap_output_iter");
B("End: StreamMessagesHandler.tap_output_iter");
C("return: output");
A --> C;
C --> B;
```

## `StreamMessagesHandler.on_chat_model_start`

```mermaid
flowchart TD;
A("Begin: StreamMessagesHandler.on_chat_model_start");
B("End: StreamMessagesHandler.on_chat_model_start");
C{"if: metadata and (not tags or TAG_NOSTREAM not in tags) ?"};
D["self.metadata[run_id] = (tuple(cast(str, metadata['langgraph_checkpoint_ns']).split(NS_SEP)), metadata)"];
A --> C;
C -->|"T"| D;
D --> B;
C -->|"F"| B;
```

## `StreamMessagesHandler.on_llm_new_token`

```mermaid
flowchart TD;
A("Begin: StreamMessagesHandler.on_llm_new_token");
B("End: StreamMessagesHandler.on_llm_new_token");
C{"if: not isinstance(chunk, ChatGenerationChunk) ?"};
D("return: ");
E{"if: (meta := self.metadata.get(run_id)) ?"};
F["filtered_tags = [t for t in tags or [] if not t.startswith('seq:step')]"];
G{"if: filtered_tags ?"};
H["meta[1]['tags'] = filtered_tags"];
I["self._emit(meta, chunk.message)"];
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
F --> G;
G -->|"T"| H;
H --> I;
G -->|"F"| I;
I --> B;
E -->|"F"| B;
```

## `StreamMessagesHandler.on_llm_end`

```mermaid
flowchart TD;
A("Begin: StreamMessagesHandler.on_llm_end");
B("End: StreamMessagesHandler.on_llm_end");
C["self.metadata.pop(run_id, None)"];
A --> C;
C --> B;
```

## `StreamMessagesHandler.on_llm_error`

```mermaid
flowchart TD;
A("Begin: StreamMessagesHandler.on_llm_error");
B("End: StreamMessagesHandler.on_llm_error");
C["self.metadata.pop(run_id, None)"];
A --> C;
C --> B;
```

## `StreamMessagesHandler.on_chain_start`

```mermaid
flowchart TD;
A("Begin: StreamMessagesHandler.on_chain_start");
B("End: StreamMessagesHandler.on_chain_start");
C{"if: metadata and kwargs.get('name') == metadata.get('langgraph_node') and (not tags or TAG_HIDDEN not in tags) ?"};
D["self.metadata[run_id] = (tuple(cast(str, metadata['langgraph_checkpoint_ns']).split(NS_SEP)), metadata)"];
E{"if: isinstance(inputs, dict) ?"};
subgraph "Begin: for (key, value) in inputs.items()"
F[/"Begin: for (key, value) in inputs.items()"\];
G[\"End: for (key, value) in inputs.items()"/];
H{"if: isinstance(value, BaseMessage) ?"};
I{"if: value.id is not None ?"};
J["self.seen.add(value.id)"];
K{"if: isinstance(value, Sequence) and not isinstance(value, str) ?"};
subgraph "Begin: for item in value"
L[/"Begin: for item in value"\];
M[\"End: for item in value"/];
N{"if: isinstance(item, BaseMessage) ?"};
O{"if: item.id is not None ?"};
P["self.seen.add(item.id)"];
end
end
A --> C;
C -->|"T"| D;
D --> E;
G --> B;
E -->|"F"| B;
C -->|"F"| B;
E -->|"T"| F;
F --> H;
H -->|"T"| I;
I -->|"T"| J;
H -->|"F"| K;
J --> G;
I -->|"F"| G;
M --> G;
K -->|"F"| G;
K -->|"T"| L;
L --> N;
N -->|"T"| O;
O -->|"T"| P;
P --> M;
O -->|"F"| M;
N -->|"F"| M;
```

## `StreamMessagesHandler.on_chain_end`

```mermaid
flowchart TD;
A("Begin: StreamMessagesHandler.on_chain_end");
B("End: StreamMessagesHandler.on_chain_end");
C{"if: (meta := self.metadata.pop(run_id, None)) ?"};
D{"if: isinstance(response, BaseMessage) ?"};
E["self._emit(meta, response, dedupe=True)"];
F{"if: isinstance(response, Sequence) ?"};
K{"if: isinstance(response, dict) ?"};
U{"if: hasattr(response, '__dir__') and callable(response.__dir__) ?"};
subgraph "Begin: for value in response"
G[/"Begin: for value in response"\];
H[\"End: for value in response"/];
I{"if: isinstance(value, BaseMessage) ?"};
J["self._emit(meta, value, dedupe=True)"];
end
subgraph "Begin: for value in response.values()"
L[/"Begin: for value in response.values()"\];
M[\"End: for value in response.values()"/];
N{"if: isinstance(value, BaseMessage) ?"};
O["self._emit(meta, value, dedupe=True)"];
P{"if: isinstance(value, Sequence) ?"};
subgraph "Begin: for item in value"
Q[/"Begin: for item in value"\];
R[\"End: for item in value"/];
S{"if: isinstance(item, BaseMessage) ?"};
T["self._emit(meta, item, dedupe=True)"];
end
end
subgraph "Begin: for key in dir(response)"
V[/"Begin: for key in dir(response)"\];
W[\"End: for key in dir(response)"/];
AH{"except AttributeError ?"};
subgraph "Begin: try"
X[/"Begin: try"\];
Y[\"End: try"/];
Z["value = getattr(response, key)"];
AA{"if: isinstance(value, BaseMessage) ?"};
AB["self._emit(meta, value, dedupe=True)"];
AC{"if: isinstance(value, Sequence) ?"};
subgraph "Begin: for item in value"
AD[/"Begin: for item in value"\];
AE[\"End: for item in value"/];
AF{"if: isinstance(item, BaseMessage) ?"};
AG["self._emit(meta, item, dedupe=True)"];
end
end
end
A --> C;
C -->|"T"| D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"F"| K;
K -->|"F"| U;
E --> B;
H --> B;
M --> B;
W --> B;
U -->|"F"| B;
C -->|"F"| B;
F -->|"T"| G;
G --> I;
I -->|"T"| J;
J --> H;
I -->|"F"| H;
K -->|"T"| L;
L --> N;
N -->|"T"| O;
N -->|"F"| P;
O --> M;
R --> M;
P -->|"F"| M;
P -->|"T"| Q;
Q --> S;
S -->|"T"| T;
T --> R;
S -->|"F"| R;
U -->|"T"| V;
Y --> AH;
AH -->|"T"| W;
AH -->|"F"| W;
V --> X;
X --> Z;
Z --> AA;
AA -->|"T"| AB;
AA -->|"F"| AC;
AB --> Y;
AE --> Y;
AC -->|"F"| Y;
AC -->|"T"| AD;
AD --> AF;
AF -->|"T"| AG;
AG --> AE;
AF -->|"F"| AE;
```

## `StreamMessagesHandler.on_chain_error`

```mermaid
flowchart TD;
A("Begin: StreamMessagesHandler.on_chain_error");
B("End: StreamMessagesHandler.on_chain_error");
C["self.metadata.pop(run_id, None)"];
A --> C;
C --> B;
```

## `is_task_id`

```mermaid
flowchart TD;
A("Begin: is_task_id");
B("End: is_task_id");
C["'Check if a string is a valid task id.'"];
G{"except Exception ?"};
H("return: False");
I("return: True");
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F["UUID(task_id)"];
end
A --> C;
E --> G;
G -->|"T"| H;
G -->|"F"| I;
I --> B;
C --> D;
D --> F;
F --> E;
```

## `read_channel`

```mermaid
flowchart TD;
A("Begin: read_channel");
B("End: read_channel");
F{"except EmptyChannelError ?"};
G{"if: catch ?"};
H("return: None");
I("raise ");
subgraph "Begin: try"
C[/"Begin: try"\];
D[\"End: try"/];
E("return: channels[chan].get()");
end
D --> F;
F -->|"T"| G;
G -->|"T"| H;
G -->|"F"| I;
H --> B;
I --> B;
F -->|"F"| B;
A --> C;
C --> E;
E --> D;
```

## `read_channels`

```mermaid
flowchart TD;
A("Begin: read_channels");
B("End: read_channels");
C{"if: isinstance(select, str) ?"};
D("return: read_channel(channels, select)");
E["values: dict[str, Any] = {}"];
L("return: values");
subgraph "Begin: for k in select"
F[/"Begin: for k in select"\];
G[\"End: for k in select"/];
K{"except EmptyChannelError ?"};
subgraph "Begin: try"
H[/"Begin: try"\];
I[\"End: try"/];
J["values[k] = read_channel(channels, k, catch=not skip_empty)"];
end
end
A --> C;
C -->|"T"| D;
C -->|"F"| E;
G --> L;
D --> B;
L --> B;
E --> F;
I --> K;
K -->|"T"| G;
K -->|"F"| G;
F --> H;
H --> J;
J --> I;
```

## `map_command`

```mermaid
flowchart TD;
A("Begin: map_command");
B("End: map_command");
C["'Map input chunk to a sequence of pending writes in the form (channel, value).'"];
D{"if: cmd.graph == Command.PARENT ?"};
E("raise InvalidUpdateError('There is no parent graph')");
F{"if: cmd.goto ?"};
G{"if: isinstance(cmd.goto, (tuple, list)) ?"};
H["sends = cmd.goto"];
I["sends = [cmd.goto]"];
Q{"if: cmd.resume is not None ?"};
R{"if: isinstance(cmd.resume, dict) and all(is_task_id(k) for k in cmd.resume) ?"};
X["(yield (NULL_TASK_ID, RESUME, cmd.resume))"];
Y{"if: cmd.update ?"};
subgraph "Begin: for send in sends"
J[/"Begin: for send in sends"\];
K[\"End: for send in sends"/];
L{"if: isinstance(send, Send) ?"};
M["(yield (NULL_TASK_ID, TASKS, send))"];
N{"if: isinstance(send, str) ?"};
O["(yield (NULL_TASK_ID, f'branch:to:{send}', START))"];
P("raise TypeError(f'In Command.goto, expected Send/str, got {type(send).__name__}')");
end
subgraph "Begin: for (tid, resume) in cmd.resume.items()"
S[/"Begin: for (tid, resume) in cmd.resume.items()"\];
T[\"End: for (tid, resume) in cmd.resume.items()"/];
U["existing: list[Any] = next((w[2] for w in pending_writes if w[0] == tid and w[1] == RESUME), [])"];
V["existing.append(resume)"];
W["(yield (tid, RESUME, existing))"];
end
subgraph "Begin: for (k, v) in cmd._update_as_tuples()"
Z[/"Begin: for (k, v) in cmd._update_as_tuples()"\];
AA[\"End: for (k, v) in cmd._update_as_tuples()"/];
AB["(yield (NULL_TASK_ID, k, v))"];
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
G -->|"T"| H;
G -->|"F"| I;
K --> Q;
F -->|"F"| Q;
Q -->|"T"| R;
R -->|"F"| X;
T --> Y;
X --> Y;
Q -->|"F"| Y;
AA --> B;
Y -->|"F"| B;
H --> J;
I --> J;
J --> L;
L -->|"T"| M;
L -->|"F"| N;
N -->|"T"| O;
N -->|"F"| P;
M --> K;
O --> K;
P --> K;
R -->|"T"| S;
S --> U;
U --> V;
V --> W;
W --> T;
Y -->|"T"| Z;
Z --> AB;
AB --> AA;
```

## `map_input`

```mermaid
flowchart TD;
A("Begin: map_input");
B("End: map_input");
C["'Map input chunk to a sequence of pending writes in the form (channel, value).'"];
D{"if: chunk is None ?"};
E("return: ");
F{"if: isinstance(input_channels, str) ?"};
G["(yield (input_channels, chunk))"];
H{"if: not isinstance(chunk, dict) ?"};
I("raise TypeError(f'Expected chunk to be a dict, got {type(chunk).__name__}')");
subgraph "Begin: for k in chunk"
J[/"Begin: for k in chunk"\];
K[\"End: for k in chunk"/];
L{"if: k in input_channels ?"};
M["(yield (k, chunk[k]))"];
N["logger.warning(f'Input channel {k} not found in {input_channels}')"];
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
E --> B;
G --> B;
K --> B;
H -->|"F"| J;
J --> L;
L -->|"T"| M;
L -->|"F"| N;
M --> K;
N --> K;
```

## `AddableValuesDict.__add__`

```mermaid
flowchart TD;
A("Begin: AddableValuesDict.__add__");
B("End: AddableValuesDict.__add__");
C("return: self | other");
A --> C;
C --> B;
```

## `AddableValuesDict.__radd__`

```mermaid
flowchart TD;
A("Begin: AddableValuesDict.__radd__");
B("End: AddableValuesDict.__radd__");
C("return: other | self");
A --> C;
C --> B;
```

## `map_output_values`

```mermaid
flowchart TD;
A("Begin: map_output_values");
B("End: map_output_values");
C["'Map pending writes (a sequence of tuples (channel, value)) to output chunk.'"];
D{"if: isinstance(output_channels, str) ?"};
E{"if: pending_writes is True or any(chan == output_channels for chan, _ in pending_writes) ?"};
F["(yield read_channel(channels, output_channels))"];
G{"if: pending_writes is True or {c for c, _ in pending_writes if c in output_channels} ?"};
H["(yield AddableValuesDict(read_channels(channels, output_channels)))"];
A --> C;
C --> D;
D -->|"T"| E;
E -->|"T"| F;
D -->|"F"| G;
G -->|"T"| H;
F --> B;
E -->|"F"| B;
H --> B;
G -->|"F"| B;
```

## `AddableUpdatesDict.__add__`

```mermaid
flowchart TD;
A("Begin: AddableUpdatesDict.__add__");
B("End: AddableUpdatesDict.__add__");
C("return: [self, other]");
A --> C;
C --> B;
```

## `AddableUpdatesDict.__radd__`

```mermaid
flowchart TD;
A("Begin: AddableUpdatesDict.__radd__");
B("End: AddableUpdatesDict.__radd__");
C("raise TypeError('AddableUpdatesDict does not support right-side addition')");
A --> C;
C --> B;
```

## `map_output_updates`

```mermaid
flowchart TD;
A("Begin: map_output_updates");
B("End: map_output_updates");
C["'Map pending writes (a sequence of tuples (channel, value)) to output chunk.'"];
D["output_tasks = [(t, ww) for t, ww in tasks if (not t.config or TAG_HIDDEN not in t.config.get('tags', EMPTY_SEQ)) and ww[0][0] != ERROR and ww[0][0] != INTERRUPT]"];
E{"if: not output_tasks ?"};
F("return: ");
G["updated: list[tuple[str, Any]] = []"];
T["grouped: dict[str, list[Any]] = {t.name: [] for t, _ in output_tasks}"];
AD{"if: cached ?"};
AE["grouped['__metadata__'] = {'cached': cached}"];
AF["(yield AddableUpdatesDict(grouped))"];
subgraph "Begin: for (task, writes) in output_tasks"
H[/"Begin: for (task, writes) in output_tasks"\];
I[\"End: for (task, writes) in output_tasks"/];
J["rtn = next((value for chan, value in writes if chan == RETURN), MISSING)"];
K{"if: rtn is not MISSING ?"};
L["updated.append((task.name, rtn))"];
M{"if: isinstance(output_channels, str) ?"};
N["updated.extend((task.name, value) for chan, value in writes if chan == output_channels)"];
O{"if: any(chan in output_channels for chan, _ in writes) ?"};
P["counts = Counter(chan for chan, _ in writes)"];
Q{"if: any(counts[chan] > 1 for chan in output_channels) ?"};
R["updated.extend((task.name, {chan: value}) for chan, value in writes if chan in output_channels)"];
S["updated.append((task.name, {chan: value for chan, value in writes if chan in output_channels}))"];
end
subgraph "Begin: for (node, value) in updated"
U[/"Begin: for (node, value) in updated"\];
V[\"End: for (node, value) in updated"/];
W["grouped[node].append(value)"];
end
subgraph "Begin: for (node, value) in grouped.items()"
X[/"Begin: for (node, value) in grouped.items()"\];
Y[\"End: for (node, value) in grouped.items()"/];
Z{"if: len(value) == 0 ?"};
AA["grouped[node] = None"];
AB{"if: len(value) == 1 ?"};
AC["grouped[node] = value[0]"];
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
I --> T;
Y --> AD;
AD -->|"T"| AE;
AE --> AF;
AD -->|"F"| AF;
AF --> B;
G --> H;
H --> J;
J --> K;
K -->|"T"| L;
K -->|"F"| M;
M -->|"T"| N;
M -->|"F"| O;
O -->|"T"| P;
P --> Q;
Q -->|"T"| R;
Q -->|"F"| S;
L --> I;
N --> I;
R --> I;
S --> I;
O -->|"F"| I;
T --> U;
U --> W;
W --> V;
V --> X;
X --> Z;
Z -->|"T"| AA;
AA --> AB;
Z -->|"F"| AB;
AB -->|"T"| AC;
AC --> Y;
AB -->|"F"| Y;
```

## `single`

```mermaid
flowchart TD;
A("Begin: single");
B("End: single");
subgraph "Begin: for item in iter"
C[/"Begin: for item in iter"\];
D[\"End: for item in iter"/];
E("return: item");
end
D --> B;
A --> C;
C --> E;
E --> D;
```

## `ChannelsManager`

```mermaid
flowchart TD;
A("Begin: ChannelsManager");
B("End: ChannelsManager");
C["'Manage channels for the lifetime of a Pregel invocation (multiple steps).'"];
D["channel_specs: dict[str, BaseChannel] = {}"];
E["managed_specs: dict[str, ManagedValueSpec] = {}"];
subgraph "Begin: for (k, v) in specs.items()"
F[/"Begin: for (k, v) in specs.items()"\];
G[\"End: for (k, v) in specs.items()"/];
H{"if: isinstance(v, BaseChannel) ?"};
I["channel_specs[k] = v"];
J{"if: skip_context and isinstance(v, ConfiguredManagedValue) and v.cls is Context ?"};
K["managed_specs[k] = Context.of(noop_context)"];
L["managed_specs[k] = v"];
end
subgraph "Begin: with ExitStack()"
M[/"Begin: with ExitStack()"\];
N[\"End: with ExitStack()"/];
O["(yield ({k: v.from_checkpoint(checkpoint['channel_values'].get(k)) for k, v in channel_specs.items()}, ManagedValueMapping({key: stack.enter_context(value.cls.enter(loop, **value.kwargs) if isinstance(value, ConfiguredManagedValue) else value.enter(loop)) for key, value in managed_specs.items()})))"];
end
A --> C;
C --> D;
D --> E;
N --> B;
E --> F;
F --> H;
H -->|"T"| I;
H -->|"F"| J;
J -->|"T"| K;
J -->|"F"| L;
I --> G;
K --> G;
L --> G;
G --> M;
M --> O;
O --> N;
```

## `noop_context`

```mermaid
flowchart TD;
A("Begin: noop_context");
B("End: noop_context");
C["(yield None)"];
A --> C;
C --> B;
```

## `DuplexStream`

```mermaid
flowchart TD;
A("Begin: DuplexStream");
B("End: DuplexStream");
G("return: StreamProtocol(__call__, {mode for s in streams for mode in s.modes})");
subgraph "Begin: for stream in streams"
C[/"Begin: for stream in streams"\];
D[\"End: for stream in streams"/];
E{"if: value[1] in stream.modes ?"};
F["stream(value)"];
end
D --> G;
G --> B;
A --> C;
C --> E;
E -->|"T"| F;
F --> D;
E -->|"F"| D;
```

## `DuplexStream.__call__`

```mermaid
flowchart TD;
A("Begin: DuplexStream.__call__");
B("End: DuplexStream.__call__");
subgraph "Begin: for stream in streams"
C[/"Begin: for stream in streams"\];
D[\"End: for stream in streams"/];
E{"if: value[1] in stream.modes ?"};
F["stream(value)"];
end
D --> B;
A --> C;
C --> E;
E -->|"T"| F;
F --> D;
E -->|"F"| D;
```

## `PregelLoop.__init__`

```mermaid
flowchart TD;
A("Begin: PregelLoop.__init__");
B("End: PregelLoop.__init__");
C["super().__init__(step=0, stop=0, config=config, stream=stream, store=store)"];
D["self.input = input"];
E["self.input_model = input_model"];
F["self.checkpointer = checkpointer"];
G["self.nodes = nodes"];
H["self.specs = specs"];
I["self.output_keys = output_keys"];
J["self.stream_keys = stream_keys"];
K["self.interrupt_after = interrupt_after"];
L["self.interrupt_before = interrupt_before"];
M["self.manager = manager"];
N["self.is_nested = CONFIG_KEY_TASK_ID in self.config.get(CONF, {})"];
O["self.skip_done_tasks = CONFIG_KEY_CHECKPOINT_ID not in config[CONF] or CONFIG_KEY_DEDUPE_TASKS in config[CONF]"];
P["self.trigger_to_nodes = trigger_to_nodes"];
Q["self.debug = debug"];
R{"if: self.stream is not None and CONFIG_KEY_STREAM in config[CONF] ?"};
S["self.stream = DuplexStream(self.stream, config[CONF][CONFIG_KEY_STREAM])"];
T["scratchpad: Optional[PregelScratchpad] = config[CONF].get(CONFIG_KEY_SCRATCHPAD)"];
U{"if: not self.config[CONF].get(CONFIG_KEY_DELEGATE) and isinstance(scratchpad, PregelScratchpad) ?"};
V{"if: (cnt := scratchpad.subgraph_counter()) ?"};
W["self.config = patch_configurable(self.config, {CONFIG_KEY_CHECKPOINT_NS: NS_SEP.join((config[CONF][CONFIG_KEY_CHECKPOINT_NS], str(cnt)))})"];
X{"if: not self.is_nested and config[CONF].get(CONFIG_KEY_CHECKPOINT_NS) ?"};
Y["self.config = patch_configurable(self.config, {CONFIG_KEY_CHECKPOINT_NS: '', CONFIG_KEY_CHECKPOINT_ID: None})"];
Z{"if: CONFIG_KEY_CHECKPOINT_MAP in self.config[CONF] and self.config[CONF].get(CONFIG_KEY_CHECKPOINT_NS) in self.config[CONF][CONFIG_KEY_CHECKPOINT_MAP] ?"};
AA["self.checkpoint_config = patch_configurable(self.config, {CONFIG_KEY_CHECKPOINT_ID: self.config[CONF][CONFIG_KEY_CHECKPOINT_MAP][self.config[CONF][CONFIG_KEY_CHECKPOINT_NS]]})"];
AB["self.checkpoint_config = self.config"];
AC["self.checkpoint_ns = tuple(cast(str, self.config[CONF][CONFIG_KEY_CHECKPOINT_NS]).split(NS_SEP)) if self.config[CONF].get(CONFIG_KEY_CHECKPOINT_NS) else ()"];
AD["self.prev_checkpoint_config = None"];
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
P --> Q;
Q --> R;
R -->|"T"| S;
S --> T;
R -->|"F"| T;
T --> U;
U -->|"T"| V;
V -->|"T"| W;
W --> X;
V -->|"F"| X;
U -->|"F"| X;
X -->|"T"| Y;
Y --> Z;
X -->|"F"| Z;
Z -->|"T"| AA;
Z -->|"F"| AB;
AA --> AC;
AB --> AC;
AC --> AD;
AD --> B;
```

## `PregelLoop.put_writes`

```mermaid
flowchart TD;
A("Begin: PregelLoop.put_writes");
B("End: PregelLoop.put_writes");
C["'Put writes for a task, to be read by the next tick.'"];
D{"if: not writes ?"};
E("return: ");
F{"if: all(w[0] in WRITES_IDX_MAP for w in writes) ?"};
G["writes = list({w[0]: w for w in writes}.values())"];
M{"if: self.checkpointer_put_writes is not None ?"};
N["config = patch_configurable(self.checkpoint_config, {CONFIG_KEY_CHECKPOINT_NS: self.config[CONF].get(CONFIG_KEY_CHECKPOINT_NS, ''), CONFIG_KEY_CHECKPOINT_ID: self.checkpoint['id']})"];
O{"if: self.checkpointer_put_writes_accepts_task_path ?"};
P{"if: hasattr(self, 'tasks') ?"};
Q["task = self.tasks.get(task_id)"];
R["task = None"];
S["self.submit(self.checkpointer_put_writes, config, writes, task_id, task_path_str(task.path) if task else '')"];
T["self.submit(self.checkpointer_put_writes, config, writes, task_id)"];
U{"if: hasattr(self, 'tasks') ?"};
V["self._output_writes(task_id, writes)"];
subgraph "Begin: for (c, v) in writes"
H[/"Begin: for (c, v) in writes"\];
I[\"End: for (c, v) in writes"/];
J{"if: c in WRITES_IDX_MAP and (idx := next((i for i, w in enumerate(self.checkpoint_pending_writes) if w[0] == task_id and w[1] == c), None)) is not None ?"};
K["self.checkpoint_pending_writes[idx] = (task_id, c, v)"];
L["self.checkpoint_pending_writes.append((task_id, c, v))"];
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
I --> M;
M -->|"T"| N;
N --> O;
O -->|"T"| P;
P -->|"T"| Q;
P -->|"F"| R;
Q --> S;
R --> S;
O -->|"F"| T;
S --> U;
T --> U;
M -->|"F"| U;
U -->|"T"| V;
V --> B;
U -->|"F"| B;
G --> H;
F -->|"F"| H;
H --> J;
J -->|"T"| K;
J -->|"F"| L;
K --> I;
L --> I;
```

## `PregelLoop.accept_push`

```mermaid
flowchart TD;
A("Begin: PregelLoop.accept_push");
B("End: PregelLoop.accept_push");
C["'Accept a PUSH from a task, potentially returning a new task to start.'"];
D{"if: self.interrupt_after and should_interrupt(self.checkpoint, self.interrupt_after, [task]) ?"};
E["self.to_interrupt.append(task)"];
F("return: ");
G["checkpoint_id_bytes = binascii.unhexlify(self.checkpoint['id'].replace('-', ''))"];
H["null_version = checkpoint_null_version(self.checkpoint)"];
I{"if: (pushed := cast(Optional[PregelExecutableTask], prepare_single_task((PUSH, task.path, write_idx, task.id, call), None, checkpoint=self.checkpoint, checkpoint_id_bytes=checkpoint_id_bytes, checkpoint_null_version=null_version, pending_writes=self.checkpoint_pending_writes, processes=self.nodes, channels=self.channels, managed=self.managed, config=task.config, step=self.step, for_execution=True, store=self.store, checkpointer=self.checkpointer, manager=self.manager))) ?"};
J{"if: self.interrupt_before and should_interrupt(self.checkpoint, self.interrupt_before, [pushed]) ?"};
K["self.to_interrupt.append(pushed)"];
L("return: ");
M["self._emit('debug', map_debug_tasks, self.step, [pushed])"];
N{"if: self.debug ?"};
O["print_step_tasks(self.step, [pushed])"];
P["self.tasks[pushed.id] = pushed"];
Q{"if: self.skip_done_tasks ?"};
R["self._match_writes({pushed.id: pushed})"];
S("return: pushed");
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| G;
G --> H;
H --> I;
I -->|"T"| J;
J -->|"T"| K;
K --> L;
J -->|"F"| M;
M --> N;
N -->|"T"| O;
O --> P;
N -->|"F"| P;
P --> Q;
Q -->|"T"| R;
R --> S;
Q -->|"F"| S;
S --> B;
I -->|"F"| B;
```

## `PregelLoop.tick`

```mermaid
flowchart TD;
A("Begin: PregelLoop.tick");
B("End: PregelLoop.tick");
C["'Execute a single iteration of the Pregel loop.\n\n        Args:\n            input_keys: The key(s) to read input from.\n\n        Returns:\n            True if more iterations are needed.\n        '"];
D{"if: self.status != 'pending' ?"};
E("raise RuntimeError("Cannot tick when status is no longer 'pending'")");
F["updated_channels: set[str] | None = None"];
G{"if: self.input not in (INPUT_DONE, INPUT_RESUMING, INPUT_SHOULD_VALIDATE) ?"};
H["updated_channels = self._first(input_keys=input_keys)"];
I{"if: self.to_interrupt ?"};
J["self.status = 'interrupt_before'"];
K("raise GraphInterrupt()");
L{"if: all(task.writes for task in self.tasks.values()) ?"};
M["writes = [w for t in self.tasks.values() for w in t.writes]"];
N{"if: self.debug ?"};
O["print_step_writes(self.step, writes, [self.stream_keys] if isinstance(self.stream_keys, str) else self.stream_keys)"];
P["(mv_writes, updated_channels) = apply_writes(self.checkpoint, self.channels, self.tasks.values(), self.checkpointer_get_next_version)"];
T{"if: self.input is INPUT_SHOULD_VALIDATE ?"};
U["self.input = INPUT_DONE"];
V["cast(Type[BaseModel], self.input_model)(**read_channels(self.channels, self.stream_keys))"];
W["self._emit('values', map_output_values, self.output_keys, writes, self.channels)"];
X["self.checkpoint_pending_writes.clear()"];
Y["self.skip_done_tasks = True"];
Z["self._put_checkpoint({'source': 'loop', 'writes': single(map_output_updates(self.output_keys, [(t, t.writes) for t in self.tasks.values()]))})"];
AA{"if: self.interrupt_after and should_interrupt(self.checkpoint, self.interrupt_after, self.tasks.values()) ?"};
AB["self.status = 'interrupt_after'"];
AC("raise GraphInterrupt()");
AD["self.config[CONF].pop(CONFIG_KEY_RESUMING, None)"];
AE("return: False");
AF{"if: self.step > self.stop ?"};
AG["self.status = 'out_of_steps'"];
AH("return: False");
AI["self.tasks = prepare_next_tasks(self.checkpoint, self.checkpoint_pending_writes, self.nodes, self.channels, self.managed, self.config, self.step, for_execution=True, manager=self.manager, store=self.store, checkpointer=self.checkpointer, trigger_to_nodes=self.trigger_to_nodes, updated_channels=updated_channels)"];
AJ["self.to_interrupt = []"];
AK{"if: self._checkpointer_put_after_previous is not None ?"};
AL["self._emit('debug', map_debug_checkpoint, self.step - 1, self.checkpoint_config, self.channels, self.stream_keys, self.checkpoint_metadata, self.checkpoint, self.tasks.values(), self.checkpoint_pending_writes, self.prev_checkpoint_config, self.output_keys)"];
AM{"if: not self.tasks ?"};
AN["self.status = 'done'"];
AO("return: False");
AP{"if: self.config[CONF].get(CONFIG_KEY_DELEGATE) ?"};
AQ("raise GraphDelegate({'config': patch_configurable(self.config, {CONFIG_KEY_DELEGATE: False}), 'input': None})");
AR{"if: self.skip_done_tasks and self.checkpoint_pending_writes ?"};
AS["self._match_writes(self.tasks)"];
AT{"if: all(task.writes for task in self.tasks.values()) ?"};
AU("return: self.tick(input_keys=input_keys)");
AV{"if: self.interrupt_before and should_interrupt(self.checkpoint, self.interrupt_before, self.tasks.values()) ?"};
AW["self.status = 'interrupt_before'"];
AX("raise GraphInterrupt()");
AY["self._emit('debug', map_debug_tasks, self.step, self.tasks.values())"];
AZ{"if: self.debug ?"};
BA["print_step_tasks(self.step, list(self.tasks.values()))"];
BF("return: True");
subgraph "Begin: for (key, values) in mv_writes.items()"
Q[/"Begin: for (key, values) in mv_writes.items()"\];
R[\"End: for (key, values) in mv_writes.items()"/];
S["self._update_mv(key, values)"];
end
subgraph "Begin: for task in self.tasks.values()"
BB[/"Begin: for task in self.tasks.values()"\];
BC[\"End: for task in self.tasks.values()"/];
BD{"if: task.writes ?"};
BE["self._output_writes(task.id, task.writes, cached=True)"];
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F --> G;
G -->|"T"| H;
G -->|"F"| I;
I -->|"T"| J;
J --> K;
I -->|"F"| L;
L -->|"T"| M;
M --> N;
N -->|"T"| O;
O --> P;
N -->|"F"| P;
R --> T;
T -->|"T"| U;
U --> V;
V --> W;
T -->|"F"| W;
W --> X;
X --> Y;
Y --> Z;
Z --> AA;
AA -->|"T"| AB;
AB --> AC;
AA -->|"F"| AD;
L -->|"F"| AE;
H --> AF;
AD --> AF;
AF -->|"T"| AG;
AG --> AH;
AF -->|"F"| AI;
AI --> AJ;
AJ --> AK;
AK -->|"T"| AL;
AL --> AM;
AK -->|"F"| AM;
AM -->|"T"| AN;
AN --> AO;
AM -->|"F"| AP;
AP -->|"T"| AQ;
AP -->|"F"| AR;
AR -->|"T"| AS;
AS --> AT;
AR -->|"F"| AT;
AT -->|"T"| AU;
AT -->|"F"| AV;
AV -->|"T"| AW;
AW --> AX;
AV -->|"F"| AY;
AY --> AZ;
AZ -->|"T"| BA;
BC --> BF;
BF --> B;
P --> Q;
Q --> S;
S --> R;
BA --> BB;
AZ -->|"F"| BB;
BB --> BD;
BD -->|"T"| BE;
BE --> BC;
BD -->|"F"| BC;
```

## `PregelLoop._match_writes`

```mermaid
flowchart TD;
A("Begin: PregelLoop._match_writes");
B("End: PregelLoop._match_writes");
subgraph "Begin: for (tid, k, v) in self.checkpoint_pending_writes"
C[/"Begin: for (tid, k, v) in self.checkpoint_pending_writes"\];
D[\"End: for (tid, k, v) in self.checkpoint_pending_writes"/];
E{"if: k in (ERROR, INTERRUPT, RESUME) ?"};
F["continue"];
G{"if: (task := tasks.get(tid)) ?"};
H{"if: k == SCHEDULED ?"};
I{"if: v == max(self.checkpoint['versions_seen'].get(INTERRUPT, {}).values(), default=None) ?"};
J["self.tasks[tid] = dataclasses.replace(task, scheduled=True)"];
K["task.writes.append((k, v))"];
end
D --> B;
A --> C;
C --> E;
E -->|"T"| F;
F --> C;
E -->|"F"| G;
G -->|"T"| H;
H -->|"T"| I;
I -->|"T"| J;
H -->|"F"| K;
J --> D;
I -->|"F"| D;
K --> D;
G -->|"F"| D;
```

## `PregelLoop._first`

```mermaid
flowchart TD;
A("Begin: PregelLoop._first");
B("End: PregelLoop._first");
C["configurable = self.config.get(CONF, {})"];
D["is_resuming = bool(self.checkpoint['channel_versions']) and bool(configurable.get(CONFIG_KEY_RESUMING, self.input is None or isinstance(self.input, Command) or not self.is_nested and self.config.get('metadata', {}).get('run_id') == self.checkpoint_metadata.get('run_id', MISSING)))"];
E["updated_channels: Optional[set[str]] = None"];
F{"if: isinstance(self.input, Command) ?"};
G{"if: self.input.resume is not None and not self.checkpointer ?"};
H("raise RuntimeError('Cannot use Command(resume=...) without checkpointer')");
I["writes: defaultdict[str, list[tuple[str, Any]]] = defaultdict(list)"];
M{"if: not writes ?"};
N("raise EmptyInputError('Received empty Command input')");
R{"if: (null_writes := [w[1:] for w in self.checkpoint_pending_writes if w[0] == NULL_TASK_ID]) ?"};
S["(mv_writes, _) = apply_writes(self.checkpoint, self.channels, [PregelTaskWrites((), INPUT, null_writes, [])], self.checkpointer_get_next_version)"];
W{"if: is_resuming ?"};
X["self.checkpoint['versions_seen'].setdefault(INTERRUPT, {})"];
AD["self._emit('values', map_output_values, self.output_keys, True, self.channels)"];
AE["self.input = INPUT_RESUMING"];
AF{"if: (input_writes := deque(map_input(input_keys, self.input))) ?"};
AG{"if: self.config[CONF].get(CONFIG_KEY_DELEGATE) ?"};
AH("raise GraphDelegate({'config': patch_configurable(self.config, {CONFIG_KEY_DELEGATE: False}), 'input': self.input})");
AI["discard_tasks = prepare_next_tasks(self.checkpoint, self.checkpoint_pending_writes, self.nodes, self.channels, self.managed, self.config, self.step, for_execution=True, store=None, checkpointer=None, manager=None)"];
AJ["(mv_writes, updated_channels) = apply_writes(self.checkpoint, self.channels, [*discard_tasks.values(), PregelTaskWrites((), INPUT, input_writes, [])], self.checkpointer_get_next_version)"];
AK["self._put_checkpoint({'source': 'input', 'writes': dict(input_writes)})"];
AL{"if: self.input_model is not None and not isinstance(self.input, self.input_model) and not isinstance(self.stream_keys, str) ?"};
AM["self.input = INPUT_SHOULD_VALIDATE"];
AN["self.input = INPUT_DONE"];
AO{"if: CONFIG_KEY_RESUMING not in configurable ?"};
AP("raise EmptyInputError(f'Received no input for {input_keys}')");
AQ["self.input = INPUT_DONE"];
AR{"if: not self.is_nested ?"};
AS["self.config = patch_configurable(self.config, {CONFIG_KEY_RESUMING: is_resuming})"];
AT("return: updated_channels");
subgraph "Begin: for (tid, c, v) in map_command(self.input, self.checkpoint_pending_writes)"
J[/"Begin: for (tid, c, v) in map_command(self.input, self.checkpoint_pending_writes)"\];
K[\"End: for (tid, c, v) in map_command(self.input, self.checkpoint_pending_writes)"/];
L["writes[tid].append((c, v))"];
end
subgraph "Begin: for (tid, ws) in writes.items()"
O[/"Begin: for (tid, ws) in writes.items()"\];
P[\"End: for (tid, ws) in writes.items()"/];
Q["self.put_writes(tid, ws)"];
end
subgraph "Begin: for (key, values) in mv_writes.items()"
T[/"Begin: for (key, values) in mv_writes.items()"\];
U[\"End: for (key, values) in mv_writes.items()"/];
V["self._update_mv(key, values)"];
end
subgraph "Begin: for k in self.channels"
Y[/"Begin: for k in self.channels"\];
Z[\"End: for k in self.channels"/];
AA{"if: k in self.checkpoint['channel_versions'] ?"};
AB["version = self.checkpoint['channel_versions'][k]"];
AC["self.checkpoint['versions_seen'][INTERRUPT][k] = version"];
end
A --> C;
C --> D;
D --> E;
E --> F;
F -->|"T"| G;
G -->|"T"| H;
G -->|"F"| I;
K --> M;
M -->|"T"| N;
P --> R;
F -->|"F"| R;
R -->|"T"| S;
U --> W;
R -->|"F"| W;
W -->|"T"| X;
Z --> AD;
AD --> AE;
W -->|"F"| AF;
AF -->|"T"| AG;
AG -->|"T"| AH;
AG -->|"F"| AI;
AI --> AJ;
AJ --> AK;
AK --> AL;
AL -->|"T"| AM;
AL -->|"F"| AN;
AF -->|"F"| AO;
AO -->|"T"| AP;
AO -->|"F"| AQ;
AE --> AR;
AM --> AR;
AN --> AR;
AQ --> AR;
AR -->|"T"| AS;
AS --> AT;
AR -->|"F"| AT;
AT --> B;
I --> J;
J --> L;
L --> K;
M -->|"F"| O;
O --> Q;
Q --> P;
S --> T;
T --> V;
V --> U;
X --> Y;
Y --> AA;
AA -->|"T"| AB;
AB --> AC;
AC --> Z;
AA -->|"F"| Z;
```

## `PregelLoop._put_checkpoint`

```mermaid
flowchart TD;
A("Begin: PregelLoop._put_checkpoint");
B("End: PregelLoop._put_checkpoint");
F["metadata['step'] = self.step"];
G["metadata['parents'] = self.config[CONF].get(CONFIG_KEY_CHECKPOINT_MAP, {})"];
H{"if: self.debug ?"};
I["print_step_checkpoint(metadata, self.channels, [self.stream_keys] if isinstance(self.stream_keys, str) else self.stream_keys)"];
J["self.checkpoint = create_checkpoint(self.checkpoint, self.channels, self.step)"];
K{"if: self._checkpointer_put_after_previous is not None ?"};
L["self.checkpoint_metadata = metadata"];
M["self.prev_checkpoint_config = self.checkpoint_config if CONFIG_KEY_CHECKPOINT_ID in self.checkpoint_config[CONF] and self.checkpoint_config[CONF][CONFIG_KEY_CHECKPOINT_ID] else None"];
N["self.checkpoint_config = {**self.checkpoint_config, CONF: {**self.checkpoint_config[CONF], CONFIG_KEY_CHECKPOINT_NS: self.config[CONF].get(CONFIG_KEY_CHECKPOINT_NS, '')}}"];
O["channel_versions = self.checkpoint['channel_versions'].copy()"];
P["new_versions = get_new_channel_versions(self.checkpoint_previous_versions, channel_versions)"];
Q["self.checkpoint_previous_versions = channel_versions"];
R["self._put_checkpoint_fut = self.submit(self._checkpointer_put_after_previous, getattr(self, '_put_checkpoint_fut', None), self.checkpoint_config, copy_checkpoint(self.checkpoint), self.checkpoint_metadata, new_versions)"];
S["self.checkpoint_config = {**self.checkpoint_config, CONF: {**self.checkpoint_config[CONF], CONFIG_KEY_CHECKPOINT_ID: self.checkpoint['id']}}"];
T["self.step += 1"];
subgraph "Begin: for (k, v) in self.config['metadata'].items()"
C[/"Begin: for (k, v) in self.config['metadata'].items()"\];
D[\"End: for (k, v) in self.config['metadata'].items()"/];
E["metadata.setdefault(k, v)"];
end
D --> F;
F --> G;
G --> H;
H -->|"T"| I;
I --> J;
H -->|"F"| J;
J --> K;
K -->|"T"| L;
L --> M;
M --> N;
N --> O;
O --> P;
P --> Q;
Q --> R;
R --> S;
S --> T;
K -->|"F"| T;
T --> B;
A --> C;
C --> E;
E --> D;
```

## `PregelLoop._update_mv`

```mermaid
flowchart TD;
A("Begin: PregelLoop._update_mv");
B("End: PregelLoop._update_mv");
C("raise NotImplementedError");
A --> C;
C --> B;
```

## `PregelLoop._suppress_interrupt`

```mermaid
flowchart TD;
A("Begin: PregelLoop._suppress_interrupt");
B("End: PregelLoop._suppress_interrupt");
C["suppress = isinstance(exc_value, GraphInterrupt) and not self.is_nested"];
D{"if: suppress ?"};
E{"if: hasattr(self, 'tasks') and self.checkpoint_pending_writes and any(task.writes for task in self.tasks.values()) ?"};
F["(mv_writes, _) = apply_writes(self.checkpoint, self.channels, self.tasks.values(), self.checkpointer_get_next_version)"];
J["self._emit('values', map_output_values, self.output_keys, [w for t in self.tasks.values() for w in t.writes], self.channels)"];
K{"if: exc_value is not None and (not exc_value.args or not exc_value.args[0]) ?"};
L["self._emit('updates', lambda: iter([{INTERRUPT: cast(GraphInterrupt, exc_value).args[0]}]))"];
M["self.output = read_channels(self.channels, self.output_keys)"];
N("return: True");
O{"if: exc_type is None ?"};
P["self.output = read_channels(self.channels, self.output_keys)"];
subgraph "Begin: for (key, values) in mv_writes.items()"
G[/"Begin: for (key, values) in mv_writes.items()"\];
H[\"End: for (key, values) in mv_writes.items()"/];
I["self._update_mv(key, values)"];
end
A --> C;
C --> D;
D -->|"T"| E;
E -->|"T"| F;
H --> J;
J --> K;
E -->|"F"| K;
K -->|"T"| L;
L --> M;
K -->|"F"| M;
M --> N;
D -->|"F"| O;
O -->|"T"| P;
N --> B;
P --> B;
O -->|"F"| B;
F --> G;
G --> I;
I --> H;
```

## `PregelLoop._emit`

```mermaid
flowchart TD;
A("Begin: PregelLoop._emit");
B("End: PregelLoop._emit");
C{"if: self.stream is None ?"};
D("return: ");
E{"if: mode not in self.stream.modes ?"};
F("return: ");
subgraph "Begin: for v in values(*args, **kwargs)"
G[/"Begin: for v in values(*args, **kwargs)"\];
H[\"End: for v in values(*args, **kwargs)"/];
I["self.stream((self.checkpoint_ns, mode, v))"];
end
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
H --> B;
E -->|"F"| G;
G --> I;
I --> H;
```

## `PregelLoop._output_writes`

```mermaid
flowchart TD;
A("Begin: PregelLoop._output_writes");
B("End: PregelLoop._output_writes");
C{"if: (task := self.tasks.get(task_id)) ?"};
D{"if: task.config is not None and TAG_HIDDEN in task.config.get('tags', EMPTY_SEQ) ?"};
E("return: ");
F{"if: writes[0][0] == INTERRUPT ?"};
G["self._emit('updates', lambda: iter([{INTERRUPT: tuple(v for w in writes if w[0] == INTERRUPT for v in (w[1] if isinstance(w[1], Sequence) else (w[1],)))}]))"];
H{"if: writes[0][0] != ERROR ?"};
I["self._emit('updates', map_output_updates, self.output_keys, [(task, writes)], cached)"];
J{"if: not cached ?"};
K["self._emit('debug', map_debug_task_results, self.step, (task, writes), self.stream_keys)"];
A --> C;
C -->|"T"| D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
G --> J;
I --> J;
H -->|"F"| J;
J -->|"T"| K;
K --> B;
J -->|"F"| B;
C -->|"F"| B;
```

## `SyncPregelLoop.__init__`

```mermaid
flowchart TD;
A("Begin: SyncPregelLoop.__init__");
B("End: SyncPregelLoop.__init__");
C["super().__init__(input, input_model=input_model, stream=stream, config=config, checkpointer=checkpointer, store=store, nodes=nodes, specs=specs, output_keys=output_keys, stream_keys=stream_keys, interrupt_after=interrupt_after, interrupt_before=interrupt_before, manager=manager, debug=debug, trigger_to_nodes=trigger_to_nodes)"];
D["self.stack = ExitStack()"];
E{"if: checkpointer ?"};
F["self.checkpointer_get_next_version = checkpointer.get_next_version"];
G["self.checkpointer_put_writes = checkpointer.put_writes"];
H["self.checkpointer_put_writes_accepts_task_path = signature(checkpointer.put_writes).parameters.get('task_path') is not None"];
I["self.checkpointer_get_next_version = increment"];
J["self._checkpointer_put_after_previous = None"];
K["self.checkpointer_put_writes = None"];
L["self.checkpointer_put_writes_accepts_task_path = False"];
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
G --> H;
E -->|"F"| I;
I --> J;
J --> K;
K --> L;
H --> B;
L --> B;
```

## `SyncPregelLoop._checkpointer_put_after_previous`

```mermaid
flowchart TD;
A("Begin: SyncPregelLoop._checkpointer_put_after_previous");
B("End: SyncPregelLoop._checkpointer_put_after_previous");
subgraph "Begin: try"
C[/"Begin: try"\];
D[\"End: try"/];
E{"if: prev is not None ?"};
F["prev.result()"];
end
D --> B;
A --> C;
C --> E;
E -->|"T"| F;
F --> D;
E -->|"F"| D;
```

## `SyncPregelLoop._update_mv`

```mermaid
flowchart TD;
A("Begin: SyncPregelLoop._update_mv");
B("End: SyncPregelLoop._update_mv");
C["managed_value = self.managed.get(key)"];
D{"if: managed_value is None ?"};
E("return: ");
F("return: self.submit(cast(WritableManagedValue, managed_value).update, values)");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F --> B;
```

## `SyncPregelLoop.__enter__`

```mermaid
flowchart TD;
A("Begin: SyncPregelLoop.__enter__");
B("End: SyncPregelLoop.__enter__");
C{"if: self.config.get(CONF, {}).get(CONFIG_KEY_ENSURE_LATEST) and self.checkpoint_config[CONF].get(CONFIG_KEY_CHECKPOINT_ID) ?"};
D{"if: self.checkpointer is None ?"};
E("raise RuntimeError('Cannot ensure latest checkpoint without checkpointer')");
F["saved = self.checkpointer.get_tuple(patch_configurable(self.checkpoint_config, {CONFIG_KEY_CHECKPOINT_ID: None}))"];
G{"if: saved is None or saved.checkpoint['id'] != self.checkpoint_config[CONF][CONFIG_KEY_CHECKPOINT_ID] ?"};
H("raise CheckpointNotLatest");
I{"if: self.checkpointer ?"};
J["saved = self.checkpointer.get_tuple(self.checkpoint_config)"];
K["saved = None"];
L{"if: saved is None ?"};
M["saved = CheckpointTuple(self.config, empty_checkpoint(), {'step': -2}, None, [])"];
N["self.checkpoint_config = {**self.config, **saved.config, CONF: {CONFIG_KEY_CHECKPOINT_NS: '', **self.config.get(CONF, {}), **saved.config.get(CONF, {})}}"];
O["self.prev_checkpoint_config = saved.parent_config"];
P["self.checkpoint = saved.checkpoint"];
Q["self.checkpoint_metadata = saved.metadata"];
R["self.checkpoint_pending_writes = [(str(tid), k, v) for tid, k, v in saved.pending_writes] if saved.pending_writes is not None else []"];
S["self.submit = self.stack.enter_context(BackgroundExecutor(self.config))"];
T["(self.channels, self.managed) = self.stack.enter_context(ChannelsManager(self.specs, self.checkpoint, self))"];
U["self.stack.push(self._suppress_interrupt)"];
V["self.status = 'pending'"];
W["self.step = self.checkpoint_metadata['step'] + 1"];
X["self.stop = self.step + self.config['recursion_limit'] + 1"];
Y["self.checkpoint_previous_versions = self.checkpoint['channel_versions'].copy()"];
Z("return: self");
A --> C;
C -->|"T"| D;
D -->|"T"| E;
D -->|"F"| F;
F --> G;
G -->|"T"| H;
C -->|"F"| I;
I -->|"T"| J;
I -->|"F"| K;
G -->|"F"| L;
J --> L;
K --> L;
L -->|"T"| M;
M --> N;
L -->|"F"| N;
N --> O;
O --> P;
P --> Q;
Q --> R;
R --> S;
S --> T;
T --> U;
U --> V;
V --> W;
W --> X;
X --> Y;
Y --> Z;
Z --> B;
```

## `SyncPregelLoop.__exit__`

```mermaid
flowchart TD;
A("Begin: SyncPregelLoop.__exit__");
B("End: SyncPregelLoop.__exit__");
C("return: self.stack.__exit__(exc_type, exc_value, traceback)");
A --> C;
C --> B;
```

## `AsyncPregelLoop.__init__`

```mermaid
flowchart TD;
A("Begin: AsyncPregelLoop.__init__");
B("End: AsyncPregelLoop.__init__");
C["super().__init__(input, input_model=input_model, stream=stream, config=config, checkpointer=checkpointer, store=store, nodes=nodes, specs=specs, output_keys=output_keys, stream_keys=stream_keys, interrupt_after=interrupt_after, interrupt_before=interrupt_before, manager=manager, debug=debug, trigger_to_nodes=trigger_to_nodes)"];
D["self.stack = AsyncExitStack()"];
E{"if: checkpointer ?"};
F["self.checkpointer_get_next_version = checkpointer.get_next_version"];
G["self.checkpointer_put_writes = checkpointer.aput_writes"];
H["self.checkpointer_put_writes_accepts_task_path = signature(checkpointer.aput_writes).parameters.get('task_path') is not None"];
I["self.checkpointer_get_next_version = increment"];
J["self._checkpointer_put_after_previous = None"];
K["self.checkpointer_put_writes = None"];
L["self.checkpointer_put_writes_accepts_task_path = False"];
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
F --> G;
G --> H;
E -->|"F"| I;
I --> J;
J --> K;
K --> L;
H --> B;
L --> B;
```

## `AsyncPregelLoop._update_mv`

```mermaid
flowchart TD;
A("Begin: AsyncPregelLoop._update_mv");
B("End: AsyncPregelLoop._update_mv");
C["managed_value = self.managed.get(key)"];
D{"if: managed_value is None ?"};
E("return: ");
F("return: self.submit(cast(WritableManagedValue, managed_value).aupdate, values)");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F --> B;
```

## `Channel.subscribe_to`

```mermaid
flowchart TD;
A("Begin: Channel.subscribe_to");
B("End: Channel.subscribe_to");
C["..."];
A --> C;
C --> B;
```

## `Channel.subscribe_to`

```mermaid
flowchart TD;
A("Begin: Channel.subscribe_to");
B("End: Channel.subscribe_to");
C["..."];
A --> C;
C --> B;
```

## `Channel.subscribe_to`

```mermaid
flowchart TD;
A("Begin: Channel.subscribe_to");
B("End: Channel.subscribe_to");
C["'Runs process.invoke() each time channels are updated,\n        with a dict of the channel values as input.'"];
D{"if: not isinstance(channels, str) and key is not None ?"};
E("raise ValueError("Can't specify a key when subscribing to multiple channels")");
F("return: PregelNode(channels=cast(Union[list[str], Mapping[str, str]], {key: channels} if isinstance(channels, str) and key is not None else [channels] if isinstance(channels, str) else {chan: chan for chan in channels}), triggers=[channels] if isinstance(channels, str) else channels, tags=tags)");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F --> B;
```

## `Channel.write_to`

```mermaid
flowchart TD;
A("Begin: Channel.write_to");
B("End: Channel.write_to");
C["'Writes to channels the result of the lambda, or None to skip writing.'"];
D("return: ChannelWrite([ChannelWriteEntry(c) for c in channels] + [ChannelWriteEntry(k, mapper=v) if callable(v) else ChannelWriteEntry(k, value=v) for k, v in kwargs.items()])");
A --> C;
C --> D;
D --> B;
```

## `Pregel.__init__`

```mermaid
flowchart TD;
A("Begin: Pregel.__init__");
B("End: Pregel.__init__");
C["self.nodes = nodes"];
D["self.channels = channels or {}"];
E["self.stream_mode = stream_mode"];
F["self.stream_eager = stream_eager"];
G["self.output_channels = output_channels"];
H["self.stream_channels = stream_channels"];
I["self.interrupt_after_nodes = interrupt_after_nodes"];
J["self.interrupt_before_nodes = interrupt_before_nodes"];
K["self.input_channels = input_channels"];
L["self.step_timeout = step_timeout"];
M["self.debug = debug if debug is not None else get_debug()"];
N["self.checkpointer = checkpointer"];
O["self.store = store"];
P["self.retry_policy = retry_policy"];
Q["self.config_type = config_type"];
R["self.input_model = input_model"];
S["self.config = config"];
T["self.trigger_to_nodes = trigger_to_nodes"];
U["self.name = name"];
V{"if: auto_validate ?"};
W["self.validate()"];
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
P --> Q;
Q --> R;
R --> S;
S --> T;
T --> U;
U --> V;
V -->|"T"| W;
W --> B;
V -->|"F"| B;
```

## `Pregel.get_graph`

```mermaid
flowchart TD;
A("Begin: Pregel.get_graph");
B("End: Pregel.get_graph");
C("raise NotImplementedError");
A --> C;
C --> B;
```

## `Pregel.copy`

```mermaid
flowchart TD;
A("Begin: Pregel.copy");
B("End: Pregel.copy");
C["attrs = {**self.__dict__, **update or {}}"];
D("return: self.__class__(**attrs)");
A --> C;
C --> D;
D --> B;
```

## `Pregel.with_config`

```mermaid
flowchart TD;
A("Begin: Pregel.with_config");
B("End: Pregel.with_config");
C("return: self.copy({'config': merge_configs(self.config, config, cast(RunnableConfig, kwargs))})");
A --> C;
C --> B;
```

## `Pregel.validate`

```mermaid
flowchart TD;
A("Begin: Pregel.validate");
B("End: Pregel.validate");
C["validate_graph(self.nodes, {k: v for k, v in self.channels.items() if isinstance(v, BaseChannel)}, self.input_channels, self.output_channels, self.stream_channels, self.interrupt_after_nodes, self.interrupt_before_nodes)"];
D["self.trigger_to_nodes = _trigger_to_nodes(self.nodes)"];
E("return: self");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `Pregel.config_specs`

```mermaid
flowchart TD;
A("Begin: Pregel.config_specs");
B("End: Pregel.config_specs");
C("return: [spec for spec in get_unique_config_specs([spec for node in self.nodes.values() for spec in node.config_specs] + (self.checkpointer.config_specs if isinstance(self.checkpointer, BaseCheckpointSaver) else []) + ([ConfigurableFieldSpec(id=name, annotation=typ, default=default, description=description) for name, typ, default, description in get_enhanced_type_hints(self.config_type)] if self.config_type is not None else [])) if spec.id not in [CONFIG_KEY_READ, CONFIG_KEY_SEND, CONFIG_KEY_CHECKPOINTER, CONFIG_KEY_RESUMING]]");
A --> C;
C --> B;
```

## `Pregel.config_schema`

```mermaid
flowchart TD;
A("Begin: Pregel.config_schema");
B("End: Pregel.config_schema");
C{"if: self.config_type is None or not is_supported_by_pydantic(self.config_type) ?"};
D("return: super().config_schema(include=include)");
E["include = include or []"];
F["fields = {'configurable': (self.config_type, None), **{field_name: (field_type, None) for field_name, field_type in get_type_hints(RunnableConfig).items() if field_name in [i for i in include if i != 'configurable']}}"];
G("return: create_model(self.get_name('Config'), field_definitions=fields)");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> F;
F --> G;
G --> B;
```

## `Pregel.get_config_jsonschema`

```mermaid
flowchart TD;
A("Begin: Pregel.get_config_jsonschema");
B("End: Pregel.get_config_jsonschema");
C["schema = self.config_schema(include=include)"];
D{"if: hasattr(schema, 'model_json_schema') ?"};
E("return: schema.model_json_schema()");
F("return: schema.schema()");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
E --> B;
F --> B;
```

## `Pregel.InputType`

```mermaid
flowchart TD;
A("Begin: Pregel.InputType");
B("End: Pregel.InputType");
C{"if: isinstance(self.input_channels, str) ?"};
D["channel = self.channels[self.input_channels]"];
E{"if: isinstance(channel, BaseChannel) ?"};
F("return: channel.UpdateType");
A --> C;
C -->|"T"| D;
D --> E;
E -->|"T"| F;
F --> B;
E -->|"F"| B;
C -->|"F"| B;
```

## `Pregel.get_input_schema`

```mermaid
flowchart TD;
A("Begin: Pregel.get_input_schema");
B("End: Pregel.get_input_schema");
C{"if: self.input_model is not None ?"};
D("return: self.input_model");
E["config = merge_configs(self.config, config)"];
F{"if: isinstance(self.input_channels, str) ?"};
G("return: super().get_input_schema(config)");
H("return: create_model(self.get_name('Input'), field_definitions={k: (c.UpdateType, None) for k in self.input_channels or self.channels.keys() if (c := self.channels[k]) and isinstance(c, BaseChannel)})");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> F;
F -->|"T"| G;
F -->|"F"| H;
G --> B;
H --> B;
```

## `Pregel.get_input_jsonschema`

```mermaid
flowchart TD;
A("Begin: Pregel.get_input_jsonschema");
B("End: Pregel.get_input_jsonschema");
C["schema = self.get_input_schema(config)"];
D{"if: hasattr(schema, 'model_json_schema') ?"};
E("return: schema.model_json_schema()");
F("return: schema.schema()");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
E --> B;
F --> B;
```

## `Pregel.OutputType`

```mermaid
flowchart TD;
A("Begin: Pregel.OutputType");
B("End: Pregel.OutputType");
C{"if: isinstance(self.output_channels, str) ?"};
D["channel = self.channels[self.output_channels]"];
E{"if: isinstance(channel, BaseChannel) ?"};
F("return: channel.ValueType");
A --> C;
C -->|"T"| D;
D --> E;
E -->|"T"| F;
F --> B;
E -->|"F"| B;
C -->|"F"| B;
```

## `Pregel.get_output_schema`

```mermaid
flowchart TD;
A("Begin: Pregel.get_output_schema");
B("End: Pregel.get_output_schema");
C["config = merge_configs(self.config, config)"];
D{"if: isinstance(self.output_channels, str) ?"};
E("return: super().get_output_schema(config)");
F("return: create_model(self.get_name('Output'), field_definitions={k: (c.ValueType, None) for k in self.output_channels if (c := self.channels[k]) and isinstance(c, BaseChannel)})");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
E --> B;
F --> B;
```

## `Pregel.get_output_jsonschema`

```mermaid
flowchart TD;
A("Begin: Pregel.get_output_jsonschema");
B("End: Pregel.get_output_jsonschema");
C["schema = self.get_output_schema(config)"];
D{"if: hasattr(schema, 'model_json_schema') ?"};
E("return: schema.model_json_schema()");
F("return: schema.schema()");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
E --> B;
F --> B;
```

## `Pregel.stream_channels_list`

```mermaid
flowchart TD;
A("Begin: Pregel.stream_channels_list");
B("End: Pregel.stream_channels_list");
C["stream_channels = self.stream_channels_asis"];
D("return: [stream_channels] if isinstance(stream_channels, str) else stream_channels");
A --> C;
C --> D;
D --> B;
```

## `Pregel.stream_channels_asis`

```mermaid
flowchart TD;
A("Begin: Pregel.stream_channels_asis");
B("End: Pregel.stream_channels_asis");
C("return: self.stream_channels or [k for k in self.channels if isinstance(self.channels[k], BaseChannel)]");
A --> C;
C --> B;
```

## `Pregel.get_subgraphs`

```mermaid
flowchart TD;
A("Begin: Pregel.get_subgraphs");
B("End: Pregel.get_subgraphs");
subgraph "Begin: for (name, node) in self.nodes.items()"
C[/"Begin: for (name, node) in self.nodes.items()"\];
D[\"End: for (name, node) in self.nodes.items()"/];
E{"if: namespace is not None ?"};
F{"if: not namespace.startswith(name) ?"};
G["continue"];
H["graph = node.subgraphs[0] if node.subgraphs else None"];
I{"if: graph ?"};
J{"if: name == namespace ?"};
K["(yield (name, graph))"];
L("return: ");
M{"if: namespace is None ?"};
N["(yield (name, graph))"];
O{"if: recurse and isinstance(graph, Pregel) ?"};
P{"if: namespace is not None ?"};
Q["namespace = namespace[len(name) + 1:]"];
R["(yield from ((f'{name}{NS_SEP}{n}', s) for n, s in graph.get_subgraphs(namespace=namespace, recurse=recurse)))"];
end
D --> B;
A --> C;
C --> E;
E -->|"T"| F;
F -->|"T"| G;
G --> C;
F -->|"F"| H;
E -->|"F"| H;
H --> I;
I -->|"T"| J;
J -->|"T"| K;
K --> L;
J -->|"F"| M;
M -->|"T"| N;
N --> O;
M -->|"F"| O;
O -->|"T"| P;
P -->|"T"| Q;
Q --> R;
P -->|"F"| R;
R --> D;
O -->|"F"| D;
I -->|"F"| D;
```

## `Pregel._prepare_state_snapshot`

```mermaid
flowchart TD;
A("Begin: Pregel._prepare_state_snapshot");
B("End: Pregel._prepare_state_snapshot");
C{"if: not saved ?"};
D("return: StateSnapshot(values={}, next=(), config=config, metadata=None, created_at=None, parent_config=None, tasks=())");
subgraph "Begin: with ChannelsManager(self.channels, saved.checkpoint, LoopProtocol(config=saved.config, step=saved.metadata.get('step', -1) + 1, stop=saved.metadata.get('step', -1) + 2), skip_context=True)"
E[/"Begin: with ChannelsManager(self.channels, saved.checkpoint, LoopProtocol(config=saved.config, step=saved.metadata.get('step', -1) + 1, stop=saved.metadata.get('step', -1) + 2), skip_context=True)"\];
F[\"End: with ChannelsManager(self.channels, saved.checkpoint, LoopProtocol(config=saved.config, step=saved.metadata.get('step', -1) + 1, stop=saved.metadata.get('step', -1) + 2), skip_context=True)"/];
G["next_tasks = prepare_next_tasks(saved.checkpoint, saved.pending_writes or [], self.nodes, channels, managed, saved.config, saved.metadata.get('step', -1) + 1, for_execution=True, store=self.store, checkpointer=self.checkpointer if isinstance(self.checkpointer, BaseCheckpointSaver) else None, manager=None)"];
H["subgraphs = dict(self.get_subgraphs())"];
I["parent_ns = saved.config[CONF].get(CONFIG_KEY_CHECKPOINT_NS, '')"];
J["task_states: dict[str, Union[RunnableConfig, StateSnapshot]] = {}"];
W{"if: (null_writes := [w[1:] for w in saved.pending_writes or [] if w[0] == NULL_TASK_ID]) ?"};
X["apply_writes(saved.checkpoint, channels, [PregelTaskWrites((), INPUT, null_writes, [])], None)"];
Y{"if: apply_pending_writes and saved.pending_writes ?"};
AG{"if: (tasks := [t for t in next_tasks.values() if t.writes]) ?"};
AH["apply_writes(saved.checkpoint, channels, tasks, None)"];
AI("return: StateSnapshot(read_channels(channels, self.stream_channels_asis), tuple(t.name for t in next_tasks.values() if not t.writes), patch_checkpoint_map(saved.config, saved.metadata), saved.metadata, saved.checkpoint['ts'], patch_checkpoint_map(saved.parent_config, saved.metadata), tasks_w_writes(next_tasks.values(), saved.pending_writes, task_states, self.stream_channels_asis))");
subgraph "Begin: for task in next_tasks.values()"
K[/"Begin: for task in next_tasks.values()"\];
L[\"End: for task in next_tasks.values()"/];
M{"if: task.name not in subgraphs ?"};
N["continue"];
O["task_ns = f'{task.name}{NS_END}{task.id}'"];
P{"if: parent_ns ?"};
Q["task_ns = f'{parent_ns}{NS_SEP}{task_ns}'"];
R{"if: not recurse ?"};
S["config = {CONF: {'thread_id': saved.config[CONF]['thread_id'], CONFIG_KEY_CHECKPOINT_NS: task_ns}}"];
T["task_states[task.id] = config"];
U["config = {CONF: {CONFIG_KEY_CHECKPOINTER: recurse, 'thread_id': saved.config[CONF]['thread_id'], CONFIG_KEY_CHECKPOINT_NS: task_ns}}"];
V["task_states[task.id] = subgraphs[task.name].get_state(config, subgraphs=True)"];
end
subgraph "Begin: for (tid, k, v) in saved.pending_writes"
Z[/"Begin: for (tid, k, v) in saved.pending_writes"\];
AA[\"End: for (tid, k, v) in saved.pending_writes"/];
AB{"if: k in (ERROR, INTERRUPT, SCHEDULED) ?"};
AC["continue"];
AD{"if: tid not in next_tasks ?"};
AE["continue"];
AF["next_tasks[tid].writes.append((k, v))"];
end
end
A --> C;
C -->|"T"| D;
F --> B;
C -->|"F"| E;
E --> G;
G --> H;
H --> I;
I --> J;
L --> W;
W -->|"T"| X;
X --> Y;
W -->|"F"| Y;
AA --> AG;
AG -->|"T"| AH;
AH --> AI;
AG -->|"F"| AI;
Y -->|"F"| AI;
AI --> F;
J --> K;
K --> M;
M -->|"T"| N;
N --> K;
M -->|"F"| O;
O --> P;
P -->|"T"| Q;
Q --> R;
P -->|"F"| R;
R -->|"T"| S;
S --> T;
R -->|"F"| U;
U --> V;
T --> L;
V --> L;
Y -->|"T"| Z;
Z --> AB;
AB -->|"T"| AC;
AC --> Z;
AB -->|"F"| AD;
AD -->|"T"| AE;
AE --> Z;
AD -->|"F"| AF;
AF --> AA;
```

## `Pregel.get_state`

```mermaid
flowchart TD;
A("Begin: Pregel.get_state");
B("End: Pregel.get_state");
C["'Get the current state of the graph.'"];
D["checkpointer: Optional[BaseCheckpointSaver] = ensure_config(config)[CONF].get(CONFIG_KEY_CHECKPOINTER, self.checkpointer)"];
E{"if: not checkpointer ?"};
F("raise ValueError('No checkpointer set')");
G{"if: (checkpoint_ns := config[CONF].get(CONFIG_KEY_CHECKPOINT_NS, '')) and CONFIG_KEY_CHECKPOINTER not in config[CONF] ?"};
H["recast = recast_checkpoint_ns(checkpoint_ns)"];
L["config = merge_configs(self.config, config) if self.config else config"];
M{"if: self.checkpointer is True ?"};
N["ns = cast(str, config[CONF][CONFIG_KEY_CHECKPOINT_NS])"];
O["config = merge_configs(config, {CONF: {CONFIG_KEY_CHECKPOINT_NS: recast_checkpoint_ns(ns)}})"];
P["saved = checkpointer.get_tuple(config)"];
Q("return: self._prepare_state_snapshot(config, saved, recurse=checkpointer if subgraphs else None, apply_pending_writes=CONFIG_KEY_CHECKPOINT_ID not in config[CONF])");
subgraph "Begin: for (_, pregel) in self.get_subgraphs(namespace=recast, recurse=True)"
I[/"Begin: for (_, pregel) in self.get_subgraphs(namespace=recast, recurse=True)"\];
J[\"End: for (_, pregel) in self.get_subgraphs(namespace=recast, recurse=True)"/];
K("return: pregel.get_state(patch_configurable(config, {CONFIG_KEY_CHECKPOINTER: checkpointer}), subgraphs=subgraphs)");
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
J --> L;
G -->|"F"| L;
L --> M;
M -->|"T"| N;
N --> O;
O --> P;
M -->|"F"| P;
P --> Q;
Q --> B;
H --> I;
I --> K;
K --> J;
```

## `Pregel.get_state_history`

```mermaid
flowchart TD;
A("Begin: Pregel.get_state_history");
B("End: Pregel.get_state_history");
C["config = ensure_config(config)"];
D["'Get the history of the state of the graph.'"];
E["checkpointer: Optional[BaseCheckpointSaver] = ensure_config(config)[CONF].get(CONFIG_KEY_CHECKPOINTER, self.checkpointer)"];
F{"if: not checkpointer ?"};
G("raise ValueError('No checkpointer set')");
H{"if: (checkpoint_ns := config[CONF].get(CONFIG_KEY_CHECKPOINT_NS, '')) and CONFIG_KEY_CHECKPOINTER not in config[CONF] ?"};
I["recast = recast_checkpoint_ns(checkpoint_ns)"];
N["config = merge_configs(self.config, config, {CONF: {CONFIG_KEY_CHECKPOINT_NS: checkpoint_ns}})"];
subgraph "Begin: for (_, pregel) in self.get_subgraphs(namespace=recast, recurse=True)"
J[/"Begin: for (_, pregel) in self.get_subgraphs(namespace=recast, recurse=True)"\];
K[\"End: for (_, pregel) in self.get_subgraphs(namespace=recast, recurse=True)"/];
L["(yield from pregel.get_state_history(patch_configurable(config, {CONFIG_KEY_CHECKPOINTER: checkpointer}), filter=filter, before=before, limit=limit))"];
M("return: ");
end
subgraph "Begin: for checkpoint_tuple in list(checkpointer.list(config, before=before, limit=limit, filter=filter))"
O[/"Begin: for checkpoint_tuple in list(checkpointer.list(config, before=before, limit=limit, filter=filter))"\];
P[\"End: for checkpoint_tuple in list(checkpointer.list(config, before=before, limit=limit, filter=filter))"/];
Q["(yield self._prepare_state_snapshot(checkpoint_tuple.config, checkpoint_tuple))"];
end
A --> C;
C --> D;
D --> E;
E --> F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
K --> N;
H -->|"F"| N;
P --> B;
I --> J;
J --> L;
L --> M;
M --> K;
N --> O;
O --> Q;
Q --> P;
```

## `Pregel.bulk_update_state`

```mermaid
flowchart TD;
A("Begin: Pregel.bulk_update_state");
B("End: Pregel.bulk_update_state");
C["'Apply updates to the graph state in bulk. Requires a checkpointer to be set.\n\n        Args:\n            config: The config to apply the updates to.\n            supersteps: A list of supersteps, each including a list of updates to apply sequentially to a graph state.\n                        Each update is a tuple of the form `(values, as_node)`.\n\n        Raises:\n            ValueError: If no checkpointer is set or no updates are provided.\n            InvalidUpdateError: If an invalid update is provided.\n\n        Returns:\n            RunnableConfig: The updated config.\n        '"];
D["checkpointer: Optional[BaseCheckpointSaver] = ensure_config(config)[CONF].get(CONFIG_KEY_CHECKPOINTER, self.checkpointer)"];
E{"if: not checkpointer ?"};
F("raise ValueError('No checkpointer set')");
G{"if: len(supersteps) == 0 ?"};
H("raise ValueError('No supersteps provided')");
I{"if: any(len(u) == 0 for u in supersteps) ?"};
J("raise ValueError('No updates provided')");
K{"if: (checkpoint_ns := config[CONF].get(CONFIG_KEY_CHECKPOINT_NS, '')) and CONFIG_KEY_CHECKPOINTER not in config[CONF] ?"};
L["recast = recast_checkpoint_ns(checkpoint_ns)"];
P["config = ensure_config(self.config, input_config)"];
Q["saved = checkpointer.get_tuple(config)"];
R["checkpoint = copy_checkpoint(saved.checkpoint) if saved else empty_checkpoint()"];
S["checkpoint_previous_versions = saved.checkpoint['channel_versions'].copy() if saved else {}"];
T["step = saved.metadata.get('step', -1) if saved else -1"];
U["checkpoint_config = patch_configurable(config, {CONFIG_KEY_CHECKPOINT_NS: config[CONF].get(CONFIG_KEY_CHECKPOINT_NS, '')})"];
V["checkpoint_metadata = config['metadata']"];
W{"if: saved ?"};
X["checkpoint_config = patch_configurable(config, saved.config[CONF])"];
Y["checkpoint_metadata = {**saved.metadata, **checkpoint_metadata}"];
CC["valid_updates: list[tuple[str, Optional[dict[str, Any]]]] = []"];
CD{"if: len(updates) == 1 ?"};
CE["(values, as_node) = updates[0]"];
CF{"if: as_node is None and not any(v for vv in checkpoint['versions_seen'].values() for v in vv.values()) ?"};
CG{"if: isinstance(self.input_channels, str) and self.input_channels in self.nodes ?"};
CH["as_node = self.input_channels"];
CI{"if: as_node is None ?"};
CJ["last_seen_by_node = sorted((v, n) for n, seen in checkpoint['versions_seen'].items() if n in self.nodes for v in seen.values())"];
CK{"if: last_seen_by_node ?"};
CL{"if: len(last_seen_by_node) == 1 ?"};
CM["as_node = last_seen_by_node[0][1]"];
CN{"if: last_seen_by_node[-1][0] != last_seen_by_node[-2][0] ?"};
CO["as_node = last_seen_by_node[-1][1]"];
CP{"if: as_node is None ?"};
CQ("raise InvalidUpdateError('Ambiguous update, specify as_node')");
CR{"if: as_node not in self.nodes ?"};
CS("raise InvalidUpdateError(f'Node {as_node} does not exist')");
CT["valid_updates.append((as_node, values))"];
DB["run_tasks: list[PregelTaskWrites] = []"];
DC["run_task_ids: list[str] = []"];
DU["(mv_writes, _) = apply_writes(checkpoint, channels, run_tasks, checkpointer.get_next_version)"];
DV["checkpoint = create_checkpoint(checkpoint, channels, step + 1)"];
DW["next_config = checkpointer.put(checkpoint_config, checkpoint, {**checkpoint_metadata, 'source': 'update', 'step': step + 1, 'writes': {as_node: values for as_node, values in valid_updates}, 'parents': saved.metadata.get('parents', {}) if saved else {}}, get_new_channel_versions(checkpoint_previous_versions, checkpoint['channel_versions']))"];
EB("return: patch_checkpoint_map(next_config, saved.metadata if saved else None)");
EC["current_config = config"];
EG("return: current_config");
subgraph "Begin: for (_, pregel) in self.get_subgraphs(namespace=recast, recurse=True)"
M[/"Begin: for (_, pregel) in self.get_subgraphs(namespace=recast, recurse=True)"\];
N[\"End: for (_, pregel) in self.get_subgraphs(namespace=recast, recurse=True)"/];
O("return: pregel.bulk_update_state(patch_configurable(config, {CONFIG_KEY_CHECKPOINTER: checkpointer}), supersteps)");
end
subgraph "Begin: with ChannelsManager(self.channels, checkpoint, LoopProtocol(config=config, step=step + 1, stop=step + 2))"
Z[/"Begin: with ChannelsManager(self.channels, checkpoint, LoopProtocol(config=config, step=step + 1, stop=step + 2))"\];
AA[\"End: with ChannelsManager(self.channels, checkpoint, LoopProtocol(config=config, step=step + 1, stop=step + 2))"/];
AB["(values, as_node) = updates[0]"];
AC{"if: values is None and as_node == END ?"};
AD{"if: len(updates) > 1 ?"};
AE("raise InvalidUpdateError('Cannot apply multiple updates when clearing state')");
AF{"if: saved is not None ?"};
AG["next_tasks = prepare_next_tasks(checkpoint, saved.pending_writes or [], self.nodes, channels, managed, saved.config, saved.metadata.get('step', -1) + 1, for_execution=True, store=self.store, checkpointer=self.checkpointer if isinstance(self.checkpointer, BaseCheckpointSaver) else None, manager=None)"];
AH{"if: (null_writes := [w[1:] for w in saved.pending_writes or [] if w[0] == NULL_TASK_ID]) ?"};
AI["apply_writes(saved.checkpoint, channels, [PregelTaskWrites((), INPUT, null_writes, [])], None)"];
AQ["apply_writes(checkpoint, channels, next_tasks.values(), None)"];
AR["next_config = checkpointer.put(checkpoint_config, create_checkpoint(checkpoint, None, step), {**checkpoint_metadata, 'source': 'update', 'step': step + 1, 'writes': {}, 'parents': saved.metadata.get('parents', {}) if saved else {}}, {})"];
AS("return: patch_checkpoint_map(next_config, saved.metadata if saved else None)");
AT{"if: values is None and as_node is None ?"};
AU{"if: len(updates) > 1 ?"};
AV("raise InvalidUpdateError('Cannot create empty checkpoint with multiple updates')");
AW["next_checkpoint = create_checkpoint(checkpoint, None, step)"];
AX["next_config = checkpointer.put(checkpoint_config, next_checkpoint, {**checkpoint_metadata, 'source': 'update', 'step': step + 1, 'writes': {}, 'parents': saved.metadata.get('parents', {}) if saved else {}}, {})"];
AY("return: patch_checkpoint_map(next_config, saved.metadata if saved else None)");
AZ{"if: as_node == INPUT ?"};
BA{"if: len(updates) > 1 ?"};
BB("raise InvalidUpdateError('Cannot apply multiple updates when updating as input')");
BC{"if: (input_writes := deque(map_input(self.input_channels, values))) ?"};
BD["apply_writes(checkpoint, channels, [PregelTaskWrites((), INPUT, input_writes, [])], checkpointer.get_next_version)"];
BE["next_step = step + 1 if saved and saved.metadata.get('step') is not None else -1"];
BF["next_config = checkpointer.put(checkpoint_config, create_checkpoint(checkpoint, channels, next_step), {**checkpoint_metadata, 'source': 'input', 'step': next_step, 'writes': dict(input_writes)}, get_new_channel_versions(checkpoint_previous_versions, checkpoint['channel_versions']))"];
BG["checkpointer.put_writes(next_config, input_writes, str(uuid5(UUID(checkpoint['id']), INPUT)))"];
BH("return: patch_checkpoint_map(next_config, saved.metadata if saved else None)");
BI("raise InvalidUpdateError(f'Received no input writes for {self.input_channels}')");
BJ{"if: values is None and as_node == '__copy__' ?"};
BK{"if: len(updates) > 1 ?"};
BL("raise InvalidUpdateError('Cannot copy checkpoint with multiple updates')");
BM["next_checkpoint = create_checkpoint(checkpoint, None, step)"];
BN["next_config = checkpointer.put(saved.parent_config or saved.config if saved else checkpoint_config, next_checkpoint, {**checkpoint_metadata, 'source': 'fork', 'step': step + 1, 'parents': saved.metadata.get('parents', {}) if saved else {}}, {})"];
BO("return: patch_checkpoint_map(next_config, saved.metadata if saved else None)");
BP{"if: CONFIG_KEY_CHECKPOINT_ID not in config[CONF] and saved is not None and saved.pending_writes ?"};
BQ["next_tasks = prepare_next_tasks(checkpoint, saved.pending_writes, self.nodes, channels, managed, saved.config, saved.metadata.get('step', -1) + 1, for_execution=True, store=self.store, checkpointer=self.checkpointer if isinstance(self.checkpointer, BaseCheckpointSaver) else None, manager=None)"];
BR{"if: (null_writes := [w[1:] for w in saved.pending_writes or [] if w[0] == NULL_TASK_ID]) ?"};
BS["apply_writes(saved.checkpoint, channels, [PregelTaskWrites((), INPUT, null_writes, [])], None)"];
CA{"if: (tasks := [t for t in next_tasks.values() if t.writes]) ?"};
CB["apply_writes(checkpoint, channels, tasks, None)"];
subgraph "Begin: for (tid, k, v) in saved.pending_writes or []"
AJ[/"Begin: for (tid, k, v) in saved.pending_writes or []"\];
AK[\"End: for (tid, k, v) in saved.pending_writes or []"/];
AL{"if: k in (ERROR, INTERRUPT, SCHEDULED) ?"};
AM["continue"];
AN{"if: tid not in next_tasks ?"};
AO["continue"];
AP["next_tasks[tid].writes.append((k, v))"];
end
subgraph "Begin: for (tid, k, v) in saved.pending_writes"
BT[/"Begin: for (tid, k, v) in saved.pending_writes"\];
BU[\"End: for (tid, k, v) in saved.pending_writes"/];
BV{"if: k in (ERROR, INTERRUPT, SCHEDULED) ?"};
BW["continue"];
BX{"if: tid not in next_tasks ?"};
BY["continue"];
BZ["next_tasks[tid].writes.append((k, v))"];
end
end
subgraph "Begin: for (values, as_node) in updates"
CU[/"Begin: for (values, as_node) in updates"\];
CV[\"End: for (values, as_node) in updates"/];
CW{"if: as_node is None ?"};
CX("raise InvalidUpdateError('as_node is required when applying multiple updates')");
CY{"if: as_node not in self.nodes ?"};
CZ("raise InvalidUpdateError(f'Node {as_node} does not exist')");
DA["valid_updates.append((as_node, values))"];
end
subgraph "Begin: for (as_node, values) in valid_updates"
DD[/"Begin: for (as_node, values) in valid_updates"\];
DE[\"End: for (as_node, values) in valid_updates"/];
DF["writers = self.nodes[as_node].flat_writers"];
DG{"if: not writers ?"};
DH("raise InvalidUpdateError(f'Node {as_node} has no writers')");
DI["writes: deque[tuple[str, Any]] = deque()"];
DJ["task = PregelTaskWrites((), as_node, writes, [INTERRUPT])"];
DK["task_id = str(uuid5(UUID(checkpoint['id']), INTERRUPT))"];
DL["run_tasks.append(task)"];
DM["run_task_ids.append(task_id)"];
DN["run = RunnableSequence(*writers) if len(writers) > 1 else writers[0]"];
DO["run.invoke(values, patch_config(config, run_name=self.name + 'UpdateState', configurable={CONFIG_KEY_SEND: partial(local_write, writes.extend, self.nodes.keys()), CONFIG_KEY_READ: partial(local_read, step + 1, checkpoint, channels, managed, task, config)}))"];
end
subgraph "Begin: for (task_id, task) in zip(run_task_ids, run_tasks)"
DP[/"Begin: for (task_id, task) in zip(run_task_ids, run_tasks)"\];
DQ[\"End: for (task_id, task) in zip(run_task_ids, run_tasks)"/];
DR["channel_writes = [w for w in task.writes if w[0] != PUSH]"];
DS{"if: saved and channel_writes ?"};
DT["checkpointer.put_writes(checkpoint_config, channel_writes, task_id)"];
end
subgraph "Begin: for (task_id, task) in zip(run_task_ids, run_tasks)"
DX[/"Begin: for (task_id, task) in zip(run_task_ids, run_tasks)"\];
DY[\"End: for (task_id, task) in zip(run_task_ids, run_tasks)"/];
DZ{"if: (push_writes := [w for w in task.writes if w[0] == PUSH]) ?"};
EA["checkpointer.put_writes(next_config, push_writes, task_id)"];
end
subgraph "Begin: for superstep in supersteps"
ED[/"Begin: for superstep in supersteps"\];
EE[\"End: for superstep in supersteps"/];
EF["current_config = perform_superstep(current_config, superstep)"];
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
G -->|"F"| I;
I -->|"T"| J;
I -->|"F"| K;
K -->|"T"| L;
N --> P;
K -->|"F"| P;
P --> Q;
Q --> R;
R --> S;
S --> T;
T --> U;
U --> V;
V --> W;
W -->|"T"| X;
X --> Y;
AA --> CC;
CC --> CD;
CD -->|"T"| CE;
CE --> CF;
CF -->|"T"| CG;
CG -->|"T"| CH;
CF -->|"F"| CI;
CI -->|"T"| CJ;
CJ --> CK;
CK -->|"T"| CL;
CL -->|"T"| CM;
CL -->|"F"| CN;
CN -->|"T"| CO;
CH --> CP;
CG -->|"F"| CP;
CM --> CP;
CO --> CP;
CN -->|"F"| CP;
CK -->|"F"| CP;
CI -->|"F"| CP;
CP -->|"T"| CQ;
CP -->|"F"| CR;
CR -->|"T"| CS;
CR -->|"F"| CT;
CT --> DB;
CV --> DB;
DB --> DC;
DQ --> DU;
DU --> DV;
DV --> DW;
DY --> EB;
EE --> EG;
EG --> B;
L --> M;
M --> O;
O --> N;
Y --> Z;
W -->|"F"| Z;
Z --> AB;
AB --> AC;
AC -->|"T"| AD;
AD -->|"T"| AE;
AD -->|"F"| AF;
AF -->|"T"| AG;
AG --> AH;
AH -->|"T"| AI;
AK --> AQ;
AQ --> AR;
AF -->|"F"| AR;
AR --> AS;
AC -->|"F"| AT;
AT -->|"T"| AU;
AU -->|"T"| AV;
AU -->|"F"| AW;
AW --> AX;
AX --> AY;
AT -->|"F"| AZ;
AZ -->|"T"| BA;
BA -->|"T"| BB;
BA -->|"F"| BC;
BC -->|"T"| BD;
BD --> BE;
BE --> BF;
BF --> BG;
BG --> BH;
BC -->|"F"| BI;
AZ -->|"F"| BJ;
BJ -->|"T"| BK;
BK -->|"T"| BL;
BK -->|"F"| BM;
BM --> BN;
BN --> BO;
BJ -->|"F"| BP;
BP -->|"T"| BQ;
BQ --> BR;
BR -->|"T"| BS;
BU --> CA;
CA -->|"T"| CB;
CB --> AA;
CA -->|"F"| AA;
BP -->|"F"| AA;
AI --> AJ;
AH -->|"F"| AJ;
AJ --> AL;
AL -->|"T"| AM;
AM --> AJ;
AL -->|"F"| AN;
AN -->|"T"| AO;
AO --> AJ;
AN -->|"F"| AP;
AP --> AK;
BS --> BT;
BR -->|"F"| BT;
BT --> BV;
BV -->|"T"| BW;
BW --> BT;
BV -->|"F"| BX;
BX -->|"T"| BY;
BY --> BT;
BX -->|"F"| BZ;
BZ --> BU;
CD -->|"F"| CU;
CU --> CW;
CW -->|"T"| CX;
CW -->|"F"| CY;
CY -->|"T"| CZ;
CY -->|"F"| DA;
DA --> CV;
DC --> DD;
DD --> DF;
DF --> DG;
DG -->|"T"| DH;
DG -->|"F"| DI;
DI --> DJ;
DJ --> DK;
DK --> DL;
DL --> DM;
DM --> DN;
DN --> DO;
DO --> DE;
DE --> DP;
DP --> DR;
DR --> DS;
DS -->|"T"| DT;
DT --> DQ;
DS -->|"F"| DQ;
DW --> DX;
DX --> DZ;
DZ -->|"T"| EA;
EA --> DY;
DZ -->|"F"| DY;
EC --> ED;
ED --> EF;
EF --> EE;
```

## `Pregel.bulk_update_state.perform_superstep`

```mermaid
flowchart TD;
A("Begin: Pregel.bulk_update_state.perform_superstep");
B("End: Pregel.bulk_update_state.perform_superstep");
C["config = ensure_config(self.config, input_config)"];
D["saved = checkpointer.get_tuple(config)"];
E["checkpoint = copy_checkpoint(saved.checkpoint) if saved else empty_checkpoint()"];
F["checkpoint_previous_versions = saved.checkpoint['channel_versions'].copy() if saved else {}"];
G["step = saved.metadata.get('step', -1) if saved else -1"];
H["checkpoint_config = patch_configurable(config, {CONFIG_KEY_CHECKPOINT_NS: config[CONF].get(CONFIG_KEY_CHECKPOINT_NS, '')})"];
I["checkpoint_metadata = config['metadata']"];
J{"if: saved ?"};
K["checkpoint_config = patch_configurable(config, saved.config[CONF])"];
L["checkpoint_metadata = {**saved.metadata, **checkpoint_metadata}"];
BP["valid_updates: list[tuple[str, Optional[dict[str, Any]]]] = []"];
BQ{"if: len(updates) == 1 ?"};
BR["(values, as_node) = updates[0]"];
BS{"if: as_node is None and not any(v for vv in checkpoint['versions_seen'].values() for v in vv.values()) ?"};
BT{"if: isinstance(self.input_channels, str) and self.input_channels in self.nodes ?"};
BU["as_node = self.input_channels"];
BV{"if: as_node is None ?"};
BW["last_seen_by_node = sorted((v, n) for n, seen in checkpoint['versions_seen'].items() if n in self.nodes for v in seen.values())"];
BX{"if: last_seen_by_node ?"};
BY{"if: len(last_seen_by_node) == 1 ?"};
BZ["as_node = last_seen_by_node[0][1]"];
CA{"if: last_seen_by_node[-1][0] != last_seen_by_node[-2][0] ?"};
CB["as_node = last_seen_by_node[-1][1]"];
CC{"if: as_node is None ?"};
CD("raise InvalidUpdateError('Ambiguous update, specify as_node')");
CE{"if: as_node not in self.nodes ?"};
CF("raise InvalidUpdateError(f'Node {as_node} does not exist')");
CG["valid_updates.append((as_node, values))"];
CO["run_tasks: list[PregelTaskWrites] = []"];
CP["run_task_ids: list[str] = []"];
DH["(mv_writes, _) = apply_writes(checkpoint, channels, run_tasks, checkpointer.get_next_version)"];
DI["checkpoint = create_checkpoint(checkpoint, channels, step + 1)"];
DJ["next_config = checkpointer.put(checkpoint_config, checkpoint, {**checkpoint_metadata, 'source': 'update', 'step': step + 1, 'writes': {as_node: values for as_node, values in valid_updates}, 'parents': saved.metadata.get('parents', {}) if saved else {}}, get_new_channel_versions(checkpoint_previous_versions, checkpoint['channel_versions']))"];
DO("return: patch_checkpoint_map(next_config, saved.metadata if saved else None)");
subgraph "Begin: with ChannelsManager(self.channels, checkpoint, LoopProtocol(config=config, step=step + 1, stop=step + 2))"
M[/"Begin: with ChannelsManager(self.channels, checkpoint, LoopProtocol(config=config, step=step + 1, stop=step + 2))"\];
N[\"End: with ChannelsManager(self.channels, checkpoint, LoopProtocol(config=config, step=step + 1, stop=step + 2))"/];
O["(values, as_node) = updates[0]"];
P{"if: values is None and as_node == END ?"};
Q{"if: len(updates) > 1 ?"};
R("raise InvalidUpdateError('Cannot apply multiple updates when clearing state')");
S{"if: saved is not None ?"};
T["next_tasks = prepare_next_tasks(checkpoint, saved.pending_writes or [], self.nodes, channels, managed, saved.config, saved.metadata.get('step', -1) + 1, for_execution=True, store=self.store, checkpointer=self.checkpointer if isinstance(self.checkpointer, BaseCheckpointSaver) else None, manager=None)"];
U{"if: (null_writes := [w[1:] for w in saved.pending_writes or [] if w[0] == NULL_TASK_ID]) ?"};
V["apply_writes(saved.checkpoint, channels, [PregelTaskWrites((), INPUT, null_writes, [])], None)"];
AD["apply_writes(checkpoint, channels, next_tasks.values(), None)"];
AE["next_config = checkpointer.put(checkpoint_config, create_checkpoint(checkpoint, None, step), {**checkpoint_metadata, 'source': 'update', 'step': step + 1, 'writes': {}, 'parents': saved.metadata.get('parents', {}) if saved else {}}, {})"];
AF("return: patch_checkpoint_map(next_config, saved.metadata if saved else None)");
AG{"if: values is None and as_node is None ?"};
AH{"if: len(updates) > 1 ?"};
AI("raise InvalidUpdateError('Cannot create empty checkpoint with multiple updates')");
AJ["next_checkpoint = create_checkpoint(checkpoint, None, step)"];
AK["next_config = checkpointer.put(checkpoint_config, next_checkpoint, {**checkpoint_metadata, 'source': 'update', 'step': step + 1, 'writes': {}, 'parents': saved.metadata.get('parents', {}) if saved else {}}, {})"];
AL("return: patch_checkpoint_map(next_config, saved.metadata if saved else None)");
AM{"if: as_node == INPUT ?"};
AN{"if: len(updates) > 1 ?"};
AO("raise InvalidUpdateError('Cannot apply multiple updates when updating as input')");
AP{"if: (input_writes := deque(map_input(self.input_channels, values))) ?"};
AQ["apply_writes(checkpoint, channels, [PregelTaskWrites((), INPUT, input_writes, [])], checkpointer.get_next_version)"];
AR["next_step = step + 1 if saved and saved.metadata.get('step') is not None else -1"];
AS["next_config = checkpointer.put(checkpoint_config, create_checkpoint(checkpoint, channels, next_step), {**checkpoint_metadata, 'source': 'input', 'step': next_step, 'writes': dict(input_writes)}, get_new_channel_versions(checkpoint_previous_versions, checkpoint['channel_versions']))"];
AT["checkpointer.put_writes(next_config, input_writes, str(uuid5(UUID(checkpoint['id']), INPUT)))"];
AU("return: patch_checkpoint_map(next_config, saved.metadata if saved else None)");
AV("raise InvalidUpdateError(f'Received no input writes for {self.input_channels}')");
AW{"if: values is None and as_node == '__copy__' ?"};
AX{"if: len(updates) > 1 ?"};
AY("raise InvalidUpdateError('Cannot copy checkpoint with multiple updates')");
AZ["next_checkpoint = create_checkpoint(checkpoint, None, step)"];
BA["next_config = checkpointer.put(saved.parent_config or saved.config if saved else checkpoint_config, next_checkpoint, {**checkpoint_metadata, 'source': 'fork', 'step': step + 1, 'parents': saved.metadata.get('parents', {}) if saved else {}}, {})"];
BB("return: patch_checkpoint_map(next_config, saved.metadata if saved else None)");
BC{"if: CONFIG_KEY_CHECKPOINT_ID not in config[CONF] and saved is not None and saved.pending_writes ?"};
BD["next_tasks = prepare_next_tasks(checkpoint, saved.pending_writes, self.nodes, channels, managed, saved.config, saved.metadata.get('step', -1) + 1, for_execution=True, store=self.store, checkpointer=self.checkpointer if isinstance(self.checkpointer, BaseCheckpointSaver) else None, manager=None)"];
BE{"if: (null_writes := [w[1:] for w in saved.pending_writes or [] if w[0] == NULL_TASK_ID]) ?"};
BF["apply_writes(saved.checkpoint, channels, [PregelTaskWrites((), INPUT, null_writes, [])], None)"];
BN{"if: (tasks := [t for t in next_tasks.values() if t.writes]) ?"};
BO["apply_writes(checkpoint, channels, tasks, None)"];
subgraph "Begin: for (tid, k, v) in saved.pending_writes or []"
W[/"Begin: for (tid, k, v) in saved.pending_writes or []"\];
X[\"End: for (tid, k, v) in saved.pending_writes or []"/];
Y{"if: k in (ERROR, INTERRUPT, SCHEDULED) ?"};
Z["continue"];
AA{"if: tid not in next_tasks ?"};
AB["continue"];
AC["next_tasks[tid].writes.append((k, v))"];
end
subgraph "Begin: for (tid, k, v) in saved.pending_writes"
BG[/"Begin: for (tid, k, v) in saved.pending_writes"\];
BH[\"End: for (tid, k, v) in saved.pending_writes"/];
BI{"if: k in (ERROR, INTERRUPT, SCHEDULED) ?"};
BJ["continue"];
BK{"if: tid not in next_tasks ?"};
BL["continue"];
BM["next_tasks[tid].writes.append((k, v))"];
end
end
subgraph "Begin: for (values, as_node) in updates"
CH[/"Begin: for (values, as_node) in updates"\];
CI[\"End: for (values, as_node) in updates"/];
CJ{"if: as_node is None ?"};
CK("raise InvalidUpdateError('as_node is required when applying multiple updates')");
CL{"if: as_node not in self.nodes ?"};
CM("raise InvalidUpdateError(f'Node {as_node} does not exist')");
CN["valid_updates.append((as_node, values))"];
end
subgraph "Begin: for (as_node, values) in valid_updates"
CQ[/"Begin: for (as_node, values) in valid_updates"\];
CR[\"End: for (as_node, values) in valid_updates"/];
CS["writers = self.nodes[as_node].flat_writers"];
CT{"if: not writers ?"};
CU("raise InvalidUpdateError(f'Node {as_node} has no writers')");
CV["writes: deque[tuple[str, Any]] = deque()"];
CW["task = PregelTaskWrites((), as_node, writes, [INTERRUPT])"];
CX["task_id = str(uuid5(UUID(checkpoint['id']), INTERRUPT))"];
CY["run_tasks.append(task)"];
CZ["run_task_ids.append(task_id)"];
DA["run = RunnableSequence(*writers) if len(writers) > 1 else writers[0]"];
DB["run.invoke(values, patch_config(config, run_name=self.name + 'UpdateState', configurable={CONFIG_KEY_SEND: partial(local_write, writes.extend, self.nodes.keys()), CONFIG_KEY_READ: partial(local_read, step + 1, checkpoint, channels, managed, task, config)}))"];
end
subgraph "Begin: for (task_id, task) in zip(run_task_ids, run_tasks)"
DC[/"Begin: for (task_id, task) in zip(run_task_ids, run_tasks)"\];
DD[\"End: for (task_id, task) in zip(run_task_ids, run_tasks)"/];
DE["channel_writes = [w for w in task.writes if w[0] != PUSH]"];
DF{"if: saved and channel_writes ?"};
DG["checkpointer.put_writes(checkpoint_config, channel_writes, task_id)"];
end
subgraph "Begin: for (task_id, task) in zip(run_task_ids, run_tasks)"
DK[/"Begin: for (task_id, task) in zip(run_task_ids, run_tasks)"\];
DL[\"End: for (task_id, task) in zip(run_task_ids, run_tasks)"/];
DM{"if: (push_writes := [w for w in task.writes if w[0] == PUSH]) ?"};
DN["checkpointer.put_writes(next_config, push_writes, task_id)"];
end
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> H;
H --> I;
I --> J;
J -->|"T"| K;
K --> L;
N --> BP;
BP --> BQ;
BQ -->|"T"| BR;
BR --> BS;
BS -->|"T"| BT;
BT -->|"T"| BU;
BS -->|"F"| BV;
BV -->|"T"| BW;
BW --> BX;
BX -->|"T"| BY;
BY -->|"T"| BZ;
BY -->|"F"| CA;
CA -->|"T"| CB;
BU --> CC;
BT -->|"F"| CC;
BZ --> CC;
CB --> CC;
CA -->|"F"| CC;
BX -->|"F"| CC;
BV -->|"F"| CC;
CC -->|"T"| CD;
CC -->|"F"| CE;
CE -->|"T"| CF;
CE -->|"F"| CG;
CG --> CO;
CI --> CO;
CO --> CP;
DD --> DH;
DH --> DI;
DI --> DJ;
DL --> DO;
DO --> B;
L --> M;
J -->|"F"| M;
M --> O;
O --> P;
P -->|"T"| Q;
Q -->|"T"| R;
Q -->|"F"| S;
S -->|"T"| T;
T --> U;
U -->|"T"| V;
X --> AD;
AD --> AE;
S -->|"F"| AE;
AE --> AF;
P -->|"F"| AG;
AG -->|"T"| AH;
AH -->|"T"| AI;
AH -->|"F"| AJ;
AJ --> AK;
AK --> AL;
AG -->|"F"| AM;
AM -->|"T"| AN;
AN -->|"T"| AO;
AN -->|"F"| AP;
AP -->|"T"| AQ;
AQ --> AR;
AR --> AS;
AS --> AT;
AT --> AU;
AP -->|"F"| AV;
AM -->|"F"| AW;
AW -->|"T"| AX;
AX -->|"T"| AY;
AX -->|"F"| AZ;
AZ --> BA;
BA --> BB;
AW -->|"F"| BC;
BC -->|"T"| BD;
BD --> BE;
BE -->|"T"| BF;
BH --> BN;
BN -->|"T"| BO;
BO --> N;
BN -->|"F"| N;
BC -->|"F"| N;
V --> W;
U -->|"F"| W;
W --> Y;
Y -->|"T"| Z;
Z --> W;
Y -->|"F"| AA;
AA -->|"T"| AB;
AB --> W;
AA -->|"F"| AC;
AC --> X;
BF --> BG;
BE -->|"F"| BG;
BG --> BI;
BI -->|"T"| BJ;
BJ --> BG;
BI -->|"F"| BK;
BK -->|"T"| BL;
BL --> BG;
BK -->|"F"| BM;
BM --> BH;
BQ -->|"F"| CH;
CH --> CJ;
CJ -->|"T"| CK;
CJ -->|"F"| CL;
CL -->|"T"| CM;
CL -->|"F"| CN;
CN --> CI;
CP --> CQ;
CQ --> CS;
CS --> CT;
CT -->|"T"| CU;
CT -->|"F"| CV;
CV --> CW;
CW --> CX;
CX --> CY;
CY --> CZ;
CZ --> DA;
DA --> DB;
DB --> CR;
CR --> DC;
DC --> DE;
DE --> DF;
DF -->|"T"| DG;
DG --> DD;
DF -->|"F"| DD;
DJ --> DK;
DK --> DM;
DM -->|"T"| DN;
DN --> DL;
DM -->|"F"| DL;
```

## `Pregel.update_state`

```mermaid
flowchart TD;
A("Begin: Pregel.update_state");
B("End: Pregel.update_state");
C["'Update the state of the graph with the given values, as if they came from\n        node `as_node`. If `as_node` is not provided, it will be set to the last node\n        that updated the state, if not ambiguous.\n        '"];
D("return: self.bulk_update_state(config, [[StateUpdate(values, as_node)]])");
A --> C;
C --> D;
D --> B;
```

## `Pregel._defaults`

```mermaid
flowchart TD;
A("Begin: Pregel._defaults");
B("End: Pregel._defaults");
C{"if: config['recursion_limit'] < 1 ?"};
D("raise ValueError('recursion_limit must be at least 1')");
E["debug = debug if debug is not None else self.debug"];
F{"if: output_keys is None ?"};
G["output_keys = self.stream_channels_asis"];
H["validate_keys(output_keys, self.channels)"];
I["interrupt_before = interrupt_before or self.interrupt_before_nodes"];
J["interrupt_after = interrupt_after or self.interrupt_after_nodes"];
K["stream_mode = stream_mode if stream_mode is not None else self.stream_mode"];
L{"if: not isinstance(stream_mode, list) ?"};
M["stream_mode = [stream_mode]"];
N{"if: CONFIG_KEY_TASK_ID in config.get(CONF, {}) ?"};
O["stream_mode = ['values']"];
P{"if: self.checkpointer is False ?"};
Q["checkpointer: Optional[BaseCheckpointSaver] = None"];
R{"if: CONFIG_KEY_CHECKPOINTER in config.get(CONF, {}) ?"};
S["checkpointer = config[CONF][CONFIG_KEY_CHECKPOINTER]"];
T{"if: self.checkpointer is True ?"};
U("raise RuntimeError('checkpointer=True cannot be used for root graphs.')");
V["checkpointer = self.checkpointer"];
W{"if: checkpointer and not config.get(CONF) ?"};
X("raise ValueError(f"Checkpointer requires one or more of the following 'configurable' keys: {[s.id for s in checkpointer.config_specs]}")");
Y{"if: CONFIG_KEY_STORE in config.get(CONF, {}) ?"};
Z["store: Optional[BaseStore] = config[CONF][CONFIG_KEY_STORE]"];
AA["store = self.store"];
AB("return: (debug, set(stream_mode), output_keys, interrupt_before, interrupt_after, checkpointer, store)");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> F;
F -->|"T"| G;
F -->|"F"| H;
G --> I;
H --> I;
I --> J;
J --> K;
K --> L;
L -->|"T"| M;
M --> N;
L -->|"F"| N;
N -->|"T"| O;
O --> P;
N -->|"F"| P;
P -->|"T"| Q;
P -->|"F"| R;
R -->|"T"| S;
R -->|"F"| T;
T -->|"T"| U;
T -->|"F"| V;
Q --> W;
S --> W;
V --> W;
W -->|"T"| X;
W -->|"F"| Y;
Y -->|"T"| Z;
Y -->|"F"| AA;
Z --> AB;
AA --> AB;
AB --> B;
```

## `Pregel.stream`

```mermaid
flowchart TD;
A("Begin: Pregel.stream");
B("End: Pregel.stream");
C["'Stream graph steps for a single input.\n\n        Args:\n            input: The input to the graph.\n            config: The configuration to use for the run.\n            stream_mode: The mode to stream output, defaults to self.stream_mode.\n                Options are:\n\n                - `values`: Emit all values in the state after each step.\n                    When used with functional API, values are emitted once at the end of the workflow.\n                - `updates`: Emit only the node or task names and updates returned by the nodes or tasks after each step.\n                    If multiple updates are made in the same step (e.g. multiple nodes are run) then those updates are emitted separately.\n                - `custom`: Emit custom data from inside nodes or tasks using `StreamWriter`.\n                - `messages`: Emit LLM messages token-by-token together with metadata for any LLM invocations inside nodes or tasks.\n                - `debug`: Emit debug events with as much information as possible for each step.\n            output_keys: The keys to stream, defaults to all non-context channels.\n            interrupt_before: Nodes to interrupt before, defaults to all nodes in the graph.\n            interrupt_after: Nodes to interrupt after, defaults to all nodes in the graph.\n            debug: Whether to print debug information during execution, defaults to False.\n            subgraphs: Whether to stream subgraphs, defaults to False.\n\n        Yields:\n            The output of each step in the graph. The output shape depends on the stream_mode.\n\n        Examples:\n            Using different stream modes with a graph:\n            ```pycon\n            >>> import operator\n            >>> from typing_extensions import Annotated, TypedDict\n            >>> from langgraph.graph import StateGraph, START\n            ...\n            >>> class State(TypedDict):\n            ...     alist: Annotated[list, operator.add]\n            ...     another_list: Annotated[list, operator.add]\n            ...\n            >>> builder = StateGraph(State)\n            >>> builder.add_node(a, lambda _state: {another_list: [hi]})\n            >>> builder.add_node(b, lambda _state: {alist: [there]})\n            >>> builder.add_edge(a, b)\n            >>> builder.add_edge(START, a)\n            >>> graph = builder.compile()\n            ```\n            With stream_mode=values:\n\n            ```pycon\n            >>> for event in graph.stream({alist: [\'Ex for stream_mode=values\']}, stream_mode=values):\n            ...     print(event)\n            {\'alist\': [\'Ex for stream_mode=values\'], \'another_list\': []}\n            {\'alist\': [\'Ex for stream_mode=values\'], \'another_list\': [\'hi\']}\n            {\'alist\': [\'Ex for stream_mode=values\', \'there\'], \'another_list\': [\'hi\']}\n            ```\n            With stream_mode=updates:\n\n            ```pycon\n            >>> for event in graph.stream({alist: [\'Ex for stream_mode=updates\']}, stream_mode=updates):\n            ...     print(event)\n            {\'a\': {\'another_list\': [\'hi\']}}\n            {\'b\': {\'alist\': [\'there\']}}\n            ```\n            With stream_mode=debug:\n\n            ```pycon\n            >>> for event in graph.stream({alist: [\'Ex for stream_mode=debug\']}, stream_mode=debug):\n            ...     print(event)\n            {\'type\': \'task\', \'timestamp\': \'2024-06-23T...+00:00\', \'step\': 1, \'payload\': {\'id\': \'...\', \'name\': \'a\', \'input\': {\'alist\': [\'Ex for stream_mode=debug\'], \'another_list\': []}, \'triggers\': [\'start:a\']}}\n            {\'type\': \'task_result\', \'timestamp\': \'2024-06-23T...+00:00\', \'step\': 1, \'payload\': {\'id\': \'...\', \'name\': \'a\', \'result\': [(\'another_list\', [\'hi\'])]}}\n            {\'type\': \'task\', \'timestamp\': \'2024-06-23T...+00:00\', \'step\': 2, \'payload\': {\'id\': \'...\', \'name\': \'b\', \'input\': {\'alist\': [\'Ex for stream_mode=debug\'], \'another_list\': [\'hi\']}, \'triggers\': [\'a\']}}\n            {\'type\': \'task_result\', \'timestamp\': \'2024-06-23T...+00:00\', \'step\': 2, \'payload\': {\'id\': \'...\', \'name\': \'b\', \'result\': [(\'alist\', [\'there\'])]}}\n            ```\n\n            With stream_mode=custom:\n\n            ```pycon\n            >>> from langgraph.types import StreamWriter\n            ...\n            >>> def node_a(state: State, writer: StreamWriter):\n            ...     writer({custom_data: foo})\n            ...     return {alist: [hi]}\n            ...\n            >>> builder = StateGraph(State)\n            >>> builder.add_node(a, node_a)\n            >>> builder.add_edge(START, a)\n            >>> graph = builder.compile()\n            ...\n            >>> for event in graph.stream({alist: [\'Ex for stream_mode=custom\']}, stream_mode=custom):\n            ...     print(event)\n            {\'custom_data\': \'foo\'}\n            ```\n\n            With stream_mode=messages:\n\n            ```pycon\n            >>> from typing_extensions import Annotated, TypedDict\n            >>> from langgraph.graph import StateGraph, START\n            >>> from langchain_openai import ChatOpenAI\n            ...\n            >>> llm = ChatOpenAI(model=gpt-4o-mini)\n            ...\n            >>> class State(TypedDict):\n            ...     question: str\n            ...     answer: str\n            ...\n            >>> def node_a(state: State):\n            ...     response = llm.invoke(state[question])\n            ...     return {answer: response.content}\n            ...\n            >>> builder = StateGraph(State)\n            >>> builder.add_node(a, node_a)\n            >>> builder.add_edge(START, a)\n            >>> graph = builder.compile()\n\n            >>> for event in graph.stream({question: What is the capital of France?}, stream_mode=messages):\n            ...     print(event)\n            (AIMessageChunk(content=\'The\', additional_kwargs={}, response_metadata={}, id=\'...\'), {\'langgraph_step\': 1, \'langgraph_node\': \'a\', \'langgraph_triggers\': [\'start:a\'], \'langgraph_path\': (\'__pregel_pull\', \'a\'), \'langgraph_checkpoint_ns\': \'...\', \'checkpoint_ns\': \'...\', \'ls_provider\': \'openai\', \'ls_model_name\': \'gpt-4o-mini\', \'ls_model_type\': \'chat\', \'ls_temperature\': 0.7})\n            (AIMessageChunk(content=\' capital\', additional_kwargs={}, response_metadata={}, id=\'...\'), {\'langgraph_step\': 1, \'langgraph_node\': \'a\', \'langgraph_triggers\': [\'start:a\'], ...})\n            (AIMessageChunk(content=\' of\', additional_kwargs={}, response_metadata={}, id=\'...\'), {...})\n            (AIMessageChunk(content=\' France\', additional_kwargs={}, response_metadata={}, id=\'...\'), {...})\n            (AIMessageChunk(content=\' is\', additional_kwargs={}, response_metadata={}, id=\'...\'), {...})\n            (AIMessageChunk(content=\' Paris\', additional_kwargs={}, response_metadata={}, id=\'...\'), {...})\n            ```\n        '"];
D["stream = SyncQueue()"];
S["config = ensure_config(self.config, config)"];
T["callback_manager = get_callback_manager_for_config(config)"];
U["run_manager = callback_manager.on_chain_start(None, input, name=config.get('run_name', self.get_name()), run_id=config.get('run_id'))"];
BC{"except BaseException as e ?"};
BD["run_manager.on_chain_error(e)"];
BE("raise ");
subgraph "Begin: while True"
E[/"Begin: while True"\];
F[\"End: while True"/];
J{"except queue.Empty ?"};
K["break"];
L{"if: subgraphs and isinstance(stream_mode, list) ?"};
M["(yield (ns, mode, payload))"];
N{"if: isinstance(stream_mode, list) ?"};
O["(yield (mode, payload))"];
P{"if: subgraphs ?"};
Q["(yield (ns, payload))"];
R["(yield payload)"];
subgraph "Begin: try"
G[/"Begin: try"\];
H[\"End: try"/];
I["(ns, mode, payload) = stream.get(block=False)"];
end
end
subgraph "Begin: try"
V[/"Begin: try"\];
W[\"End: try"/];
X["(debug, stream_modes, output_keys, interrupt_before_, interrupt_after_, checkpointer, store) = self._defaults(config, stream_mode=stream_mode, output_keys=output_keys, interrupt_before=interrupt_before, interrupt_after=interrupt_after, debug=debug)"];
Y{"if: self.checkpointer is True ?"};
Z["ns = cast(str, config[CONF][CONFIG_KEY_CHECKPOINT_NS])"];
AA["config[CONF][CONFIG_KEY_CHECKPOINT_NS] = recast_checkpoint_ns(ns)"];
AB{"if: 'messages' in stream_modes ?"};
AC["run_manager.inheritable_handlers.append(StreamMessagesHandler(stream.put))"];
AD{"if: 'custom' in stream_modes ?"};
AE["config[CONF][CONFIG_KEY_STREAM_WRITER] = lambda c: stream.put(((), 'custom', c))"];
AX["(yield from output())"];
AY{"if: loop.status == 'out_of_steps' ?"};
AZ["msg = create_error_message(message=f"Recursion limit of {config['recursion_limit']} reached without hitting a stop condition. You can increase the limit by setting the `recursion_limit` config key.", error_code=ErrorCode.GRAPH_RECURSION_LIMIT)"];
BA("raise GraphRecursionError(msg)");
BB["run_manager.on_chain_end(loop.output)"];
subgraph "Begin: with SyncPregelLoop(input, input_model=self.input_model, stream=StreamProtocol(stream.put, stream_modes), config=config, store=store, checkpointer=checkpointer, nodes=self.nodes, specs=self.channels, output_keys=output_keys, stream_keys=self.stream_channels_asis, interrupt_before=interrupt_before_, interrupt_after=interrupt_after_, manager=run_manager, debug=debug, trigger_to_nodes=self.trigger_to_nodes)"
AF[/"Begin: with SyncPregelLoop(input, input_model=self.input_model, stream=StreamProtocol(stream.put, stream_modes), config=config, store=store, checkpointer=checkpointer, nodes=self.nodes, specs=self.channels, output_keys=output_keys, stream_keys=self.stream_channels_asis, interrupt_before=interrupt_before_, interrupt_after=interrupt_after_, manager=run_manager, debug=debug, trigger_to_nodes=self.trigger_to_nodes)"\];
AG[\"End: with SyncPregelLoop(input, input_model=self.input_model, stream=StreamProtocol(stream.put, stream_modes), config=config, store=store, checkpointer=checkpointer, nodes=self.nodes, specs=self.channels, output_keys=output_keys, stream_keys=self.stream_channels_asis, interrupt_before=interrupt_before_, interrupt_after=interrupt_after_, manager=run_manager, debug=debug, trigger_to_nodes=self.trigger_to_nodes)"/];
AH["runner = PregelRunner(submit=config[CONF].get(CONFIG_KEY_RUNNER_SUBMIT, weakref.WeakMethod(loop.submit)), put_writes=weakref.WeakMethod(loop.put_writes), schedule_task=weakref.WeakMethod(loop.accept_push), node_finished=config[CONF].get(CONFIG_KEY_NODE_FINISHED))"];
AI{"if: subgraphs ?"};
AJ["loop.config[CONF][CONFIG_KEY_STREAM] = loop.stream"];
AK{"if: self.stream_eager or subgraphs or 'messages' in stream_modes or 'custom' in stream_modes ?"};
AL["waiter: Optional[concurrent.futures.Future] = None"];
AM["loop.stack.callback(stream._count.release)"];
AN{"if: waiter is None or waiter.done() ?"};
AO["waiter = loop.submit(stream.wait)"];
AP("return: waiter");
AQ("return: waiter");
AR["get_waiter = None"];
subgraph "Begin: while loop.tick(input_keys=self.input_channels)"
AS[/"Begin: while loop.tick(input_keys=self.input_channels)"\];
AT[\"End: while loop.tick(input_keys=self.input_channels)"/];
subgraph "Begin: for _ in runner.tick(loop.tasks.values(), timeout=self.step_timeout, retry_policy=self.retry_policy, get_waiter=get_waiter)"
AU[/"Begin: for _ in runner.tick(loop.tasks.values(), timeout=self.step_timeout, retry_policy=self.retry_policy, get_waiter=get_waiter)"\];
AV[\"End: for _ in runner.tick(loop.tasks.values(), timeout=self.step_timeout, retry_policy=self.retry_policy, get_waiter=get_waiter)"/];
AW["(yield from output())"];
end
end
end
end
A --> C;
C --> D;
F --> S;
S --> T;
T --> U;
W --> BC;
BC -->|"T"| BD;
BD --> BE;
BE --> B;
BC -->|"F"| B;
D --> E;
H --> J;
J -->|"T"| K;
K --> F;
J -->|"F"| L;
L -->|"T"| M;
L -->|"F"| N;
N -->|"T"| O;
N -->|"F"| P;
P -->|"T"| Q;
P -->|"F"| R;
M --> F;
O --> F;
Q --> F;
R --> F;
E --> G;
G --> I;
I --> H;
U --> V;
V --> X;
X --> Y;
Y -->|"T"| Z;
Z --> AA;
AA --> AB;
Y -->|"F"| AB;
AB -->|"T"| AC;
AC --> AD;
AB -->|"F"| AD;
AD -->|"T"| AE;
AG --> AX;
AX --> AY;
AY -->|"T"| AZ;
AZ --> BA;
AY -->|"F"| BB;
BB --> W;
AE --> AF;
AD -->|"F"| AF;
AF --> AH;
AH --> AI;
AI -->|"T"| AJ;
AJ --> AK;
AI -->|"F"| AK;
AK -->|"T"| AL;
AL --> AM;
AM --> AN;
AN -->|"T"| AO;
AO --> AP;
AN -->|"F"| AQ;
AK -->|"F"| AR;
AT --> AG;
AR --> AS;
AV --> AT;
AS --> AU;
AU --> AW;
AW --> AV;
```

## `Pregel.stream.output`

```mermaid
flowchart TD;
A("Begin: Pregel.stream.output");
B("End: Pregel.stream.output");
subgraph "Begin: while True"
C[/"Begin: while True"\];
D[\"End: while True"/];
H{"except queue.Empty ?"};
I["break"];
J{"if: subgraphs and isinstance(stream_mode, list) ?"};
K["(yield (ns, mode, payload))"];
L{"if: isinstance(stream_mode, list) ?"};
M["(yield (mode, payload))"];
N{"if: subgraphs ?"};
O["(yield (ns, payload))"];
P["(yield payload)"];
subgraph "Begin: try"
E[/"Begin: try"\];
F[\"End: try"/];
G["(ns, mode, payload) = stream.get(block=False)"];
end
end
D --> B;
A --> C;
F --> H;
H -->|"T"| I;
I --> D;
H -->|"F"| J;
J -->|"T"| K;
J -->|"F"| L;
L -->|"T"| M;
L -->|"F"| N;
N -->|"T"| O;
N -->|"F"| P;
K --> D;
M --> D;
O --> D;
P --> D;
C --> E;
E --> G;
G --> F;
```

## `Pregel.stream.get_waiter`

```mermaid
flowchart TD;
A("Begin: Pregel.stream.get_waiter");
B("End: Pregel.stream.get_waiter");
C{"if: waiter is None or waiter.done() ?"};
D["waiter = loop.submit(stream.wait)"];
E("return: waiter");
F("return: waiter");
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| F;
E --> B;
F --> B;
```

## `Pregel.output`

```mermaid
flowchart TD;
A("Begin: Pregel.output");
B("End: Pregel.output");
subgraph "Begin: while True"
C[/"Begin: while True"\];
D[\"End: while True"/];
H{"except asyncio.QueueEmpty ?"};
I["break"];
J{"if: subgraphs and isinstance(stream_mode, list) ?"};
K["(yield (ns, mode, payload))"];
L{"if: isinstance(stream_mode, list) ?"};
M["(yield (mode, payload))"];
N{"if: subgraphs ?"};
O["(yield (ns, payload))"];
P["(yield payload)"];
subgraph "Begin: try"
E[/"Begin: try"\];
F[\"End: try"/];
G["(ns, mode, payload) = stream.get_nowait()"];
end
end
D --> B;
A --> C;
F --> H;
H -->|"T"| I;
I --> D;
H -->|"F"| J;
J -->|"T"| K;
J -->|"F"| L;
L -->|"T"| M;
L -->|"F"| N;
N -->|"T"| O;
N -->|"F"| P;
K --> D;
M --> D;
O --> D;
P --> D;
C --> E;
E --> G;
G --> F;
```

## `Pregel.get_waiter`

```mermaid
flowchart TD;
A("Begin: Pregel.get_waiter");
B("End: Pregel.get_waiter");
C("return: aioloop.create_task(stream.wait())");
A --> C;
C --> B;
```

## `Pregel.invoke`

```mermaid
flowchart TD;
A("Begin: Pregel.invoke");
B("End: Pregel.invoke");
C["'Run the graph with a single input and config.\n\n        Args:\n            input: The input data for the graph. It can be a dictionary or any other type.\n            config: Optional. The configuration for the graph run.\n            stream_mode: Optional[str]. The stream mode for the graph run. Default is values.\n            output_keys: Optional. The output keys to retrieve from the graph run.\n            interrupt_before: Optional. The nodes to interrupt the graph run before.\n            interrupt_after: Optional. The nodes to interrupt the graph run after.\n            debug: Optional. Enable debug mode for the graph run.\n            **kwargs: Additional keyword arguments to pass to the graph run.\n\n        Returns:\n            The output of the graph run. If stream_mode is values, it returns the latest output.\n            If stream_mode is not values, it returns a list of output chunks.\n        '"];
D["output_keys = output_keys if output_keys is not None else self.output_channels"];
E{"if: stream_mode == 'values' ?"};
F["latest: Union[dict[str, Any], Any] = None"];
G["chunks = []"];
M{"if: stream_mode == 'values' ?"};
N("return: latest");
O("return: chunks");
subgraph "Begin: for chunk in self.stream(input, config, stream_mode=stream_mode, output_keys=output_keys, interrupt_before=interrupt_before, interrupt_after=interrupt_after, debug=debug, **kwargs)"
H[/"Begin: for chunk in self.stream(input, config, stream_mode=stream_mode, output_keys=output_keys, interrupt_before=interrupt_before, interrupt_after=interrupt_after, debug=debug, **kwargs)"\];
I[\"End: for chunk in self.stream(input, config, stream_mode=stream_mode, output_keys=output_keys, interrupt_before=interrupt_before, interrupt_after=interrupt_after, debug=debug, **kwargs)"/];
J{"if: stream_mode == 'values' ?"};
K["latest = chunk"];
L["chunks.append(chunk)"];
end
A --> C;
C --> D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
I --> M;
M -->|"T"| N;
M -->|"F"| O;
N --> B;
O --> B;
F --> H;
G --> H;
H --> J;
J -->|"T"| K;
J -->|"F"| L;
K --> I;
L --> I;
```

## `_trigger_to_nodes`

```mermaid
flowchart TD;
A("Begin: _trigger_to_nodes");
B("End: _trigger_to_nodes");
C["'Index from a trigger to nodes that depend on it.'"];
D["trigger_to_nodes: defaultdict[str, list[str]] = defaultdict(list)"];
J("return: dict(trigger_to_nodes)");
subgraph "Begin: for (name, node) in nodes.items()"
E[/"Begin: for (name, node) in nodes.items()"\];
F[\"End: for (name, node) in nodes.items()"/];
subgraph "Begin: for trigger in node.triggers"
G[/"Begin: for trigger in node.triggers"\];
H[\"End: for trigger in node.triggers"/];
I["trigger_to_nodes[trigger].append(name)"];
end
end
A --> C;
C --> D;
F --> J;
J --> B;
D --> E;
H --> F;
E --> G;
G --> I;
I --> H;
```

## `run_with_retry`

```mermaid
flowchart TD;
A("Begin: run_with_retry");
B("End: run_with_retry");
C["'Run a task with retries.'"];
D["retry_policy = task.retry_policy or retry_policy"];
E["interval = retry_policy.initial_interval if retry_policy else 0"];
F["attempts = 0"];
G["config = task.config"];
H{"if: configurable is not None ?"};
I["config = patch_configurable(config, configurable)"];
subgraph "Begin: while True"
J[/"Begin: while True"\];
K[\"End: while True"/];
P{"except ParentCommand as exc ?"};
Q["ns: str = config[CONF][CONFIG_KEY_CHECKPOINT_NS]"];
R["cmd = exc.args[0]"];
S{"if: cmd.graph == ns ?"};
W["break"];
X{"if: cmd.graph == Command.PARENT ?"};
Y["parts = ns.split(NS_SEP)"];
Z{"if: parts[-1].isdigit() ?"};
AA["parts.pop()"];
AB["parent_ns = NS_SEP.join(parts[:-1])"];
AC["exc.args = (replace(cmd, graph=parent_ns),)"];
AD("raise ");
AE{"except GraphBubbleUp ?"};
AF("raise ");
AG{"except Exception as exc ?"};
AH{"if: SUPPORTS_EXC_NOTES ?"};
AI["exc.add_note(fDuring task with name '{task.name}' and id '{task.id}')"];
AJ{"if: retry_policy is None ?"};
AK("raise ");
AL["attempts += 1"];
AM{"if: isinstance(retry_policy.retry_on, Sequence) ?"};
AN{"if: not isinstance(exc, tuple(retry_policy.retry_on)) ?"};
AO("raise ");
AP{"if: isinstance(retry_policy.retry_on, type) and issubclass(retry_policy.retry_on, Exception) ?"};
AQ{"if: not isinstance(exc, retry_policy.retry_on) ?"};
AR("raise ");
AS{"if: callable(retry_policy.retry_on) ?"};
AT{"if: not retry_policy.retry_on(exc) ?"};
AU("raise ");
AV("raise TypeError('retry_on must be an Exception class, a list or tuple of Exception classes, or a callable')");
AW{"if: attempts >= retry_policy.max_attempts ?"};
AX("raise ");
AY["interval = min(retry_policy.max_interval, interval * retry_policy.backoff_factor)"];
AZ["time.sleep(interval + random.uniform(0, 1) if retry_policy.jitter else interval)"];
BA["logger.info(f'Retrying task {task.name} after {interval:.2f} seconds (attempt {attempts}) after {exc.__class__.__name__} {exc}', exc_info=exc)"];
BB["config = patch_configurable(config, {CONFIG_KEY_RESUMING: True})"];
subgraph "Begin: try"
L[/"Begin: try"\];
M[\"End: try"/];
N["task.writes.clear()"];
O("return: task.proc.invoke(task.input, config)");
end
subgraph "Begin: for w in task.writers"
T[/"Begin: for w in task.writers"\];
U[\"End: for w in task.writers"/];
V["w.invoke(cmd, config)"];
end
end
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> H;
H -->|"T"| I;
K --> B;
I --> J;
H -->|"F"| J;
M --> P;
P -->|"T"| Q;
Q --> R;
R --> S;
U --> W;
W --> K;
S -->|"F"| X;
X -->|"T"| Y;
Y --> Z;
Z -->|"T"| AA;
AA --> AB;
Z -->|"F"| AB;
AB --> AC;
AC --> AD;
X -->|"F"| AD;
P -->|"F"| AE;
AE -->|"T"| AF;
AE -->|"F"| AG;
AG -->|"T"| AH;
AH -->|"T"| AI;
AI --> AJ;
AH -->|"F"| AJ;
AJ -->|"T"| AK;
AJ -->|"F"| AL;
AL --> AM;
AM -->|"T"| AN;
AN -->|"T"| AO;
AM -->|"F"| AP;
AP -->|"T"| AQ;
AQ -->|"T"| AR;
AP -->|"F"| AS;
AS -->|"T"| AT;
AT -->|"T"| AU;
AS -->|"F"| AV;
AN -->|"F"| AW;
AQ -->|"F"| AW;
AT -->|"F"| AW;
AW -->|"T"| AX;
AW -->|"F"| AY;
AY --> AZ;
AZ --> BA;
BA --> BB;
AD --> K;
AF --> K;
BB --> K;
AG -->|"F"| K;
J --> L;
L --> N;
N --> O;
O --> M;
S -->|"T"| T;
T --> V;
V --> U;
```

## `map_debug_tasks`

```mermaid
flowchart TD;
A("Begin: map_debug_tasks");
B("End: map_debug_tasks");
C["'Produce task events for stream_mode=debug.'"];
D["ts = datetime.now(timezone.utc).isoformat()"];
subgraph "Begin: for task in tasks"
E[/"Begin: for task in tasks"\];
F[\"End: for task in tasks"/];
G{"if: task.config is not None and TAG_HIDDEN in task.config.get('tags', []) ?"};
H["continue"];
I["(yield {'type': 'task', 'timestamp': ts, 'step': step, 'payload': {'id': task.id, 'name': task.name, 'input': task.input, 'triggers': task.triggers}})"];
end
A --> C;
C --> D;
F --> B;
D --> E;
E --> G;
G -->|"T"| H;
H --> E;
G -->|"F"| I;
I --> F;
```

## `map_debug_task_results`

```mermaid
flowchart TD;
A("Begin: map_debug_task_results");
B("End: map_debug_task_results");
C["'Produce task_result events for stream_mode=debug.'"];
D["stream_channels_list = [stream_keys] if isinstance(stream_keys, str) else stream_keys"];
E["(task, writes) = task_tup"];
F["(yield {'type': 'task_result', 'timestamp': datetime.now(timezone.utc).isoformat(), 'step': step, 'payload': {'id': task.id, 'name': task.name, 'error': next((w[1] for w in writes if w[0] == ERROR), None), 'result': [w for w in writes if w[0] in stream_channels_list or w[0] == RETURN], 'interrupts': [asdict(v) for w in writes if w[0] == INTERRUPT for v in (w[1] if isinstance(w[1], Sequence) else [w[1]])]}})"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `map_debug_checkpoint`

```mermaid
flowchart TD;
A("Begin: map_debug_checkpoint");
B("End: map_debug_checkpoint");
C["'Produce checkpoint events for stream_mode=debug.'"];
D["parent_ns = config[CONF].get(CONFIG_KEY_CHECKPOINT_NS, '')"];
E["task_states: dict[str, Union[RunnableConfig, StateSnapshot]] = {}"];
N["(yield {'type': 'checkpoint', 'timestamp': checkpoint['ts'], 'step': step, 'payload': {'config': patch_checkpoint_map(config, metadata), 'parent_config': patch_checkpoint_map(parent_config, metadata), 'values': read_channels(channels, stream_channels), 'metadata': metadata, 'next': [t.name for t in tasks], 'tasks': [{'id': t.id, 'name': t.name, 'error': t.error, 'state': t.state} if t.error else {'id': t.id, 'name': t.name, 'result': t.result, 'interrupts': tuple(asdict(i) for i in t.interrupts), 'state': t.state} if t.result else {'id': t.id, 'name': t.name, 'interrupts': tuple(asdict(i) for i in t.interrupts), 'state': t.state} for t in tasks_w_writes(tasks, pending_writes, task_states, output_keys)]}})"];
subgraph "Begin: for task in tasks"
F[/"Begin: for task in tasks"\];
G[\"End: for task in tasks"/];
H{"if: not task.subgraphs ?"};
I["continue"];
J["task_ns = f'{task.name}{NS_END}{task.id}'"];
K{"if: parent_ns ?"};
L["task_ns = f'{parent_ns}{NS_SEP}{task_ns}'"];
M["task_states[task.id] = {CONF: {'thread_id': config[CONF]['thread_id'], CONFIG_KEY_CHECKPOINT_NS: task_ns}}"];
end
A --> C;
C --> D;
D --> E;
G --> N;
N --> B;
E --> F;
F --> H;
H -->|"T"| I;
I --> F;
H -->|"F"| J;
J --> K;
K -->|"T"| L;
L --> M;
K -->|"F"| M;
M --> G;
```

## `print_step_tasks`

```mermaid
flowchart TD;
A("Begin: print_step_tasks");
B("End: print_step_tasks");
C["n_tasks = len(next_tasks)"];
D["print(f{get_colored_text(f'[{step}:tasks]', color='blue')}  + get_bolded_text(fStarting {n_tasks} task{('s' if n_tasks != 1 else '')} for step {step}:\n) + '\n'.join(f- {get_colored_text(task.name, 'green')} -> {pformat(task.input)} for task in next_tasks))"];
A --> C;
C --> D;
D --> B;
```

## `print_step_writes`

```mermaid
flowchart TD;
A("Begin: print_step_writes");
B("End: print_step_writes");
C["by_channel: dict[str, list[Any]] = defaultdict(list)"];
H["print(f{get_colored_text(f'[{step}:writes]', color='blue')}  + get_bolded_text(fFinished step {step} with writes to {len(by_channel)} channel{('s' if len(by_channel) != 1 else '')}:\n) + '\n'.join(f- {get_colored_text(name, 'yellow')} -> {', '.join(pformat(v) for v in vals)} for name, vals in by_channel.items()))"];
subgraph "Begin: for (channel, value) in writes"
D[/"Begin: for (channel, value) in writes"\];
E[\"End: for (channel, value) in writes"/];
F{"if: channel in whitelist ?"};
G["by_channel[channel].append(value)"];
end
A --> C;
E --> H;
H --> B;
C --> D;
D --> F;
F -->|"T"| G;
G --> E;
F -->|"F"| E;
```

## `print_step_checkpoint`

```mermaid
flowchart TD;
A("Begin: print_step_checkpoint");
B("End: print_step_checkpoint");
C["step = metadata['step']"];
D["print(f{get_colored_text(f'[{step}:checkpoint]', color='blue')}  + get_bolded_text(f'State at the end of step {step}:\n') + pformat(read_channels(channels, whitelist), depth=3))"];
A --> C;
C --> D;
D --> B;
```

## `tasks_w_writes`

```mermaid
flowchart TD;
A("Begin: tasks_w_writes");
B("End: tasks_w_writes");
C["'Apply writes / subgraph states to tasks to be returned in a StateSnapshot.'"];
D["pending_writes = pending_writes or []"];
E["out: list[PregelTask] = []"];
J("return: tuple(out)");
subgraph "Begin: for task in tasks"
F[/"Begin: for task in tasks"\];
G[\"End: for task in tasks"/];
H["rtn = next((val for tid, chan, val in pending_writes if tid == task.id and chan == RETURN), MISSING)"];
I["out.append(PregelTask(task.id, task.name, task.path, next((exc for tid, n, exc in pending_writes if tid == task.id and n == ERROR), None), tuple(v for tid, n, vv in pending_writes if tid == task.id and n == INTERRUPT for v in (vv if isinstance(vv, Sequence) else [vv])), states.get(task.id) if states else None, (rtn if rtn is not MISSING else next((val for tid, chan, val in pending_writes if tid == task.id and chan == output_keys), None) if isinstance(output_keys, str) else {chan: val for tid, chan, val in pending_writes if tid == task.id and (chan == output_keys if isinstance(output_keys, str) else chan in output_keys)}) if any(w[0] == task.id and w[1] not in (ERROR, INTERRUPT) for w in pending_writes) else None))"];
end
A --> C;
C --> D;
D --> E;
G --> J;
J --> B;
E --> F;
F --> H;
H --> I;
I --> G;
```

## `PregelProtocol.with_config`

```mermaid
flowchart TD;
A("Begin: PregelProtocol.with_config");
B("End: PregelProtocol.with_config");
C["..."];
A --> C;
C --> B;
```

## `PregelProtocol.get_graph`

```mermaid
flowchart TD;
A("Begin: PregelProtocol.get_graph");
B("End: PregelProtocol.get_graph");
C["..."];
A --> C;
C --> B;
```

## `PregelProtocol.get_state`

```mermaid
flowchart TD;
A("Begin: PregelProtocol.get_state");
B("End: PregelProtocol.get_state");
C["..."];
A --> C;
C --> B;
```

## `PregelProtocol.get_state_history`

```mermaid
flowchart TD;
A("Begin: PregelProtocol.get_state_history");
B("End: PregelProtocol.get_state_history");
C["..."];
A --> C;
C --> B;
```

## `PregelProtocol.aget_state_history`

```mermaid
flowchart TD;
A("Begin: PregelProtocol.aget_state_history");
B("End: PregelProtocol.aget_state_history");
C["..."];
A --> C;
C --> B;
```

## `PregelProtocol.bulk_update_state`

```mermaid
flowchart TD;
A("Begin: PregelProtocol.bulk_update_state");
B("End: PregelProtocol.bulk_update_state");
C["..."];
A --> C;
C --> B;
```

## `PregelProtocol.update_state`

```mermaid
flowchart TD;
A("Begin: PregelProtocol.update_state");
B("End: PregelProtocol.update_state");
C["..."];
A --> C;
C --> B;
```

## `PregelProtocol.stream`

```mermaid
flowchart TD;
A("Begin: PregelProtocol.stream");
B("End: PregelProtocol.stream");
C["..."];
A --> C;
C --> B;
```

## `PregelProtocol.astream`

```mermaid
flowchart TD;
A("Begin: PregelProtocol.astream");
B("End: PregelProtocol.astream");
C["..."];
A --> C;
C --> B;
```

## `PregelProtocol.invoke`

```mermaid
flowchart TD;
A("Begin: PregelProtocol.invoke");
B("End: PregelProtocol.invoke");
C["..."];
A --> C;
C --> B;
```

## `get_new_channel_versions`

```mermaid
flowchart TD;
A("Begin: get_new_channel_versions");
B("End: get_new_channel_versions");
C["'Get subset of current_versions that are newer than previous_versions.'"];
D{"if: previous_versions ?"};
E["version_type = type(next(iter(current_versions.values()), None))"];
F["null_version = version_type()"];
G["new_versions = {k: v for k, v in current_versions.items() if v > previous_versions.get(k, null_version)}"];
H["new_versions = current_versions"];
I("return: new_versions");
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
F --> G;
D -->|"F"| H;
G --> I;
H --> I;
I --> B;
```

## `find_subgraph_pregel`

```mermaid
flowchart TD;
A("Begin: find_subgraph_pregel");
B("End: find_subgraph_pregel");
C["candidates: list[Runnable] = [candidate]"];
Q("return: None");
subgraph "Begin: for c in candidates"
D[/"Begin: for c in candidates"\];
E[\"End: for c in candidates"/];
F{"if: isinstance(c, PregelProtocol) and (not isinstance(c, Pregel) or c.checkpointer is not False) ?"};
G("return: c");
H{"if: isinstance(c, RunnableSequence) or isinstance(c, RunnableSeq) ?"};
I["candidates.extend(c.steps)"];
J{"if: isinstance(c, RunnableLambda) ?"};
K["candidates.extend(c.deps)"];
L{"if: isinstance(c, RunnableCallable) ?"};
M{"if: c.func is not None ?"};
N["candidates.extend(nl.__self__ if hasattr(nl, '__self__') else nl for nl in get_function_nonlocals(c.func))"];
O{"if: c.afunc is not None ?"};
P["candidates.extend(nl.__self__ if hasattr(nl, '__self__') else nl for nl in get_function_nonlocals(c.afunc))"];
end
A --> C;
E --> Q;
Q --> B;
C --> D;
D --> F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
H -->|"F"| J;
J -->|"T"| K;
J -->|"F"| L;
L -->|"T"| M;
M -->|"T"| N;
M -->|"F"| O;
O -->|"T"| P;
G --> E;
I --> E;
K --> E;
N --> E;
P --> E;
O -->|"F"| E;
L -->|"F"| E;
```

## `get_function_nonlocals`

```mermaid
flowchart TD;
A("Begin: get_function_nonlocals");
B("End: get_function_nonlocals");
C["'Get the nonlocal variables accessed by a function.\n\n    Args:\n        func: The function to check.\n\n    Returns:\n        List[Any]: The nonlocal variables accessed by the function.\n    '"];
AD{"except (SyntaxError, TypeError, OSError, SystemError) ?"};
AE("return: []");
AF("return: values");
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F["code = inspect.getsource(func)"];
G["tree = ast.parse(textwrap.dedent(code))"];
H["visitor = FunctionNonLocals()"];
I["visitor.visit(tree)"];
J["values: list[Any] = []"];
K["closure = inspect.getclosurevars(func.__wrapped__) if hasattr(func, '__wrapped__') and callable(func.__wrapped__) else inspect.getclosurevars(func)"];
L["candidates = {**closure.globals, **closure.nonlocals}"];
subgraph "Begin: for (k, v) in candidates.items()"
M[/"Begin: for (k, v) in candidates.items()"\];
N[\"End: for (k, v) in candidates.items()"/];
O{"if: k in visitor.nonlocals ?"};
P["values.append(v)"];
subgraph "Begin: for kk in visitor.nonlocals"
Q[/"Begin: for kk in visitor.nonlocals"\];
R[\"End: for kk in visitor.nonlocals"/];
S{"if: '.' in kk and kk.startswith(k) ?"};
T["vv = v"];
subgraph "Begin: for part in kk.split('.')[1:]"
U[/"Begin: for part in kk.split('.')[1:]"\];
V[\"End: for part in kk.split('.')[1:]"/];
W{"if: vv is None ?"};
X["break"];
AB{"except AttributeError ?"};
AC["break"];
subgraph "Begin: try"
Y[/"Begin: try"\];
Z[\"End: try"/];
AA["vv = getattr(vv, part)"];
end
end
end
end
end
A --> C;
E --> AD;
AD -->|"T"| AE;
AD -->|"F"| AF;
AF --> B;
C --> D;
D --> F;
F --> G;
G --> H;
H --> I;
I --> J;
J --> K;
K --> L;
N --> E;
L --> M;
M --> O;
O -->|"T"| P;
R --> N;
P --> Q;
O -->|"F"| Q;
Q --> S;
S -->|"T"| T;
V --> R;
S -->|"F"| R;
T --> U;
U --> W;
W -->|"T"| X;
X --> V;
Z --> AB;
AB -->|"T"| AC;
AC --> V;
AB -->|"F"| V;
W -->|"F"| Y;
Y --> AA;
AA --> Z;
```

## `FunctionNonLocals.__init__`

```mermaid
flowchart TD;
A("Begin: FunctionNonLocals.__init__");
B("End: FunctionNonLocals.__init__");
C["self.nonlocals: set[str] = set()"];
A --> C;
C --> B;
```

## `FunctionNonLocals.visit_FunctionDef`

```mermaid
flowchart TD;
A("Begin: FunctionNonLocals.visit_FunctionDef");
B("End: FunctionNonLocals.visit_FunctionDef");
C["'Visit a function definition.\n\n        Args:\n            node: The node to visit.\n\n        Returns:\n            Any: The result of the visit.\n        '"];
D["visitor = NonLocals()"];
E["visitor.visit(node)"];
F["self.nonlocals.update(visitor.loads - visitor.stores)"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `FunctionNonLocals.visit_AsyncFunctionDef`

```mermaid
flowchart TD;
A("Begin: FunctionNonLocals.visit_AsyncFunctionDef");
B("End: FunctionNonLocals.visit_AsyncFunctionDef");
C["'Visit an async function definition.\n\n        Args:\n            node: The node to visit.\n\n        Returns:\n            Any: The result of the visit.\n        '"];
D["visitor = NonLocals()"];
E["visitor.visit(node)"];
F["self.nonlocals.update(visitor.loads - visitor.stores)"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `FunctionNonLocals.visit_Lambda`

```mermaid
flowchart TD;
A("Begin: FunctionNonLocals.visit_Lambda");
B("End: FunctionNonLocals.visit_Lambda");
C["'Visit a lambda function.\n\n        Args:\n            node: The node to visit.\n\n        Returns:\n            Any: The result of the visit.\n        '"];
D["visitor = NonLocals()"];
E["visitor.visit(node)"];
F["self.nonlocals.update(visitor.loads - visitor.stores)"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `NonLocals.__init__`

```mermaid
flowchart TD;
A("Begin: NonLocals.__init__");
B("End: NonLocals.__init__");
C["self.loads: set[str] = set()"];
D["self.stores: set[str] = set()"];
A --> C;
C --> D;
D --> B;
```

## `NonLocals.visit_Name`

```mermaid
flowchart TD;
A("Begin: NonLocals.visit_Name");
B("End: NonLocals.visit_Name");
C["'Visit a name node.\n\n        Args:\n            node: The node to visit.\n\n        Returns:\n            Any: The result of the visit.\n        '"];
D{"if: isinstance(node.ctx, ast.Load) ?"};
E["self.loads.add(node.id)"];
F{"if: isinstance(node.ctx, ast.Store) ?"};
G["self.stores.add(node.id)"];
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
E --> B;
G --> B;
F -->|"F"| B;
```

## `NonLocals.visit_Attribute`

```mermaid
flowchart TD;
A("Begin: NonLocals.visit_Attribute");
B("End: NonLocals.visit_Attribute");
C["'Visit an attribute node.\n\n        Args:\n            node: The node to visit.\n\n        Returns:\n            Any: The result of the visit.\n        '"];
D{"if: isinstance(node.ctx, ast.Load) ?"};
E["parent = node.value"];
F["attr_expr = node.attr"];
K{"if: isinstance(parent, ast.Name) ?"};
L["self.loads.add(parent.id + '.' + attr_expr)"];
M["self.loads.discard(parent.id)"];
N{"if: isinstance(parent, ast.Call) ?"};
O{"if: isinstance(parent.func, ast.Name) ?"};
P["self.loads.add(parent.func.id)"];
Q["parent = parent.func"];
R["attr_expr = ''"];
Y{"if: isinstance(parent, ast.Name) ?"};
Z["self.loads.add(parent.id + '.' + attr_expr)"];
subgraph "Begin: while isinstance(parent, ast.Attribute)"
G[/"Begin: while isinstance(parent, ast.Attribute)"\];
H[\"End: while isinstance(parent, ast.Attribute)"/];
I["attr_expr = parent.attr + '.' + attr_expr"];
J["parent = parent.value"];
end
subgraph "Begin: while isinstance(parent, ast.Attribute)"
S[/"Begin: while isinstance(parent, ast.Attribute)"\];
T[\"End: while isinstance(parent, ast.Attribute)"/];
U{"if: attr_expr ?"};
V["attr_expr = parent.attr + '.' + attr_expr"];
W["attr_expr = parent.attr"];
X["parent = parent.value"];
end
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
H --> K;
K -->|"T"| L;
L --> M;
K -->|"F"| N;
N -->|"T"| O;
O -->|"T"| P;
O -->|"F"| Q;
Q --> R;
T --> Y;
Y -->|"T"| Z;
M --> B;
P --> B;
Z --> B;
Y -->|"F"| B;
N -->|"F"| B;
D -->|"F"| B;
F --> G;
G --> I;
I --> J;
J --> H;
R --> S;
S --> U;
U -->|"T"| V;
U -->|"F"| W;
V --> X;
W --> X;
X --> T;
```

## `WritesProtocol.path`

```mermaid
flowchart TD;
A("Begin: WritesProtocol.path");
B("End: WritesProtocol.path");
C["..."];
A --> C;
C --> B;
```

## `WritesProtocol.name`

```mermaid
flowchart TD;
A("Begin: WritesProtocol.name");
B("End: WritesProtocol.name");
C["..."];
A --> C;
C --> B;
```

## `WritesProtocol.writes`

```mermaid
flowchart TD;
A("Begin: WritesProtocol.writes");
B("End: WritesProtocol.writes");
C["..."];
A --> C;
C --> B;
```

## `WritesProtocol.triggers`

```mermaid
flowchart TD;
A("Begin: WritesProtocol.triggers");
B("End: WritesProtocol.triggers");
C["..."];
A --> C;
C --> B;
```

## `Call.__init__`

```mermaid
flowchart TD;
A("Begin: Call.__init__");
B("End: Call.__init__");
C["self.func = func"];
D["self.input = input"];
E["self.retry = retry"];
F["self.callbacks = callbacks"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> B;
```

## `should_interrupt`

```mermaid
flowchart TD;
A("Begin: should_interrupt");
B("End: should_interrupt");
C["'Check if the graph should be interrupted based on current state.'"];
D["version_type = type(next(iter(checkpoint['channel_versions'].values()), None))"];
E["null_version = version_type()"];
F["seen = checkpoint['versions_seen'].get(INTERRUPT, {})"];
G["any_updates_since_prev_interrupt = any(version > seen.get(chan, null_version) for chan, version in checkpoint['channel_versions'].items())"];
H("return: [task for task in tasks if (not task.config or TAG_HIDDEN not in task.config.get('tags', EMPTY_SEQ) if interrupt_nodes == '*' else task.name in interrupt_nodes)] if any_updates_since_prev_interrupt else []");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> H;
H --> B;
```

## `local_read`

```mermaid
flowchart TD;
A("Begin: local_read");
B("End: local_read");
C["'Function injected under CONFIG_KEY_READ in task config, to read current state.\n    Used by conditional edges to read a copy of the state with reflecting the writes\n    from that node only.'"];
D{"if: isinstance(select, str) ?"};
E["managed_keys = []"];
K["managed_keys = [k for k in select if k in managed]"];
L["select = [k for k in select if k not in managed]"];
M["updated = set(select).intersection(c for c, _ in task.writes)"];
N{"if: fresh and updated ?"};
S["values = read_channels(channels, select)"];
T{"if: managed_keys ?"};
U["values.update({k: managed[k]() for k in managed_keys})"];
V("return: values");
subgraph "Begin: for (c, _) in task.writes"
F[/"Begin: for (c, _) in task.writes"\];
G[\"End: for (c, _) in task.writes"/];
H{"if: c == select ?"};
I["updated = {c}"];
J["break"];
end
subgraph "Begin: with ChannelsManager({k: v for k, v in channels.items() if k in updated}, checkpoint, LoopProtocol(config=config, step=step, stop=step + 1), skip_context=True)"
O[/"Begin: with ChannelsManager({k: v for k, v in channels.items() if k in updated}, checkpoint, LoopProtocol(config=config, step=step, stop=step + 1), skip_context=True)"\];
P[\"End: with ChannelsManager({k: v for k, v in channels.items() if k in updated}, checkpoint, LoopProtocol(config=config, step=step, stop=step + 1), skip_context=True)"/];
Q["apply_writes(copy_checkpoint(checkpoint), local_channels, [task], None)"];
R["values = read_channels({**channels, **local_channels}, select)"];
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| K;
K --> L;
L --> M;
G --> N;
M --> N;
N -->|"F"| S;
P --> T;
S --> T;
T -->|"T"| U;
U --> V;
T -->|"F"| V;
V --> B;
E --> F;
F --> H;
H -->|"T"| I;
I --> J;
J --> G;
H -->|"F"| G;
N -->|"T"| O;
O --> Q;
Q --> R;
R --> P;
```

## `local_write`

```mermaid
flowchart TD;
A("Begin: local_write");
B("End: local_write");
C["'Function injected under CONFIG_KEY_SEND in task config, to write to channels.\n    Validates writes and forwards them to `commit` function.'"];
K["commit(writes)"];
subgraph "Begin: for (chan, value) in writes"
D[/"Begin: for (chan, value) in writes"\];
E[\"End: for (chan, value) in writes"/];
F{"if: chan in (PUSH, TASKS) and value is not None ?"};
G{"if: not isinstance(value, Send) ?"};
H("raise InvalidUpdateError(f'Expected Send, got {value}')");
I{"if: value.node not in process_keys ?"};
J("raise InvalidUpdateError(f'Invalid node name {value.node} in packet')");
end
A --> C;
E --> K;
K --> B;
C --> D;
D --> F;
F -->|"T"| G;
G -->|"T"| H;
G -->|"F"| I;
I -->|"T"| J;
J --> E;
I -->|"F"| E;
F -->|"F"| E;
```

## `increment`

```mermaid
flowchart TD;
A("Begin: increment");
B("End: increment");
C["'Default channel versioning function, increments the current int version.'"];
D("return: current + 1 if current is not None else 1");
A --> C;
C --> D;
D --> B;
```

## `apply_writes`

```mermaid
flowchart TD;
A("Begin: apply_writes");
B("End: apply_writes");
C["'Apply writes from a set of tasks (usually the tasks from a Pregel step)\n    to the checkpoint and channels, and return managed values writes to be applied\n    externally.\n\n    Args:\n        checkpoint: The checkpoint to update.\n        channels: The channels to update.\n        tasks: The tasks to apply writes from.\n        get_next_version: Optional function to determine the next version of a channel.\n\n    Returns:\n        A tuple containing the managed values writes to be applied externally, and\n        the set of channels that were updated in this step.\n    '"];
D["tasks = sorted(tasks, key=lambda t: task_path_str(t.path[:3]))"];
E["bump_step = any(t.triggers for t in tasks)"];
I{"if: checkpoint['channel_versions'] ?"};
J["max_version = max(checkpoint['channel_versions'].values())"];
K["max_version = None"];
P{"if: checkpoint['pending_sends'] and bump_step ?"};
Q["checkpoint['pending_sends'].clear()"];
R["pending_writes_by_channel: dict[str, list[Any]] = defaultdict(list)"];
S["pending_writes_by_managed: dict[str, list[Any]] = defaultdict(list)"];
AD{"if: checkpoint['channel_versions'] ?"};
AE["max_version = max(checkpoint['channel_versions'].values())"];
AF["max_version = None"];
AG["updated_channels: set[str] = set()"];
AN{"if: bump_step ?"};
AT("return: (pending_writes_by_managed, updated_channels)");
subgraph "Begin: for task in tasks"
F[/"Begin: for task in tasks"\];
G[\"End: for task in tasks"/];
H["checkpoint['versions_seen'].setdefault(task.name, {}).update({chan: checkpoint['channel_versions'][chan] for chan in task.triggers if chan in checkpoint['channel_versions']})"];
end
subgraph "Begin: for chan in {chan for task in tasks for chan in task.triggers if chan not in RESERVED and chan in channels}"
L[/"Begin: for chan in {chan for task in tasks for chan in task.triggers if chan not in RESERVED and chan in channels}"\];
M[\"End: for chan in {chan for task in tasks for chan in task.triggers if chan not in RESERVED and chan in channels}"/];
N{"if: channels[chan].consume() and get_next_version is not None ?"};
O["checkpoint['channel_versions'][chan] = get_next_version(max_version, channels[chan])"];
end
subgraph "Begin: for task in tasks"
T[/"Begin: for task in tasks"\];
U[\"End: for task in tasks"/];
subgraph "Begin: for (chan, val) in task.writes"
V[/"Begin: for (chan, val) in task.writes"\];
W[\"End: for (chan, val) in task.writes"/];
X{"if: chan in (NO_WRITES, PUSH, RESUME, INTERRUPT, RETURN, ERROR) ?"};
Y{"if: chan == TASKS ?"};
Z["checkpoint['pending_sends'].append(val)"];
AA{"if: chan in channels ?"};
AB["pending_writes_by_channel[chan].append(val)"];
AC["pending_writes_by_managed[chan].append(val)"];
end
end
subgraph "Begin: for (chan, vals) in pending_writes_by_channel.items()"
AH[/"Begin: for (chan, vals) in pending_writes_by_channel.items()"\];
AI[\"End: for (chan, vals) in pending_writes_by_channel.items()"/];
AJ{"if: chan in channels ?"};
AK{"if: channels[chan].update(vals) and get_next_version is not None ?"};
AL["checkpoint['channel_versions'][chan] = get_next_version(max_version, channels[chan])"];
AM["updated_channels.add(chan)"];
end
subgraph "Begin: for chan in channels"
AO[/"Begin: for chan in channels"\];
AP[\"End: for chan in channels"/];
AQ{"if: channels[chan].is_available() and chan not in updated_channels ?"};
AR{"if: channels[chan].update(EMPTY_SEQ) and get_next_version is not None ?"};
AS["checkpoint['channel_versions'][chan] = get_next_version(max_version, channels[chan])"];
end
A --> C;
C --> D;
D --> E;
G --> I;
I -->|"T"| J;
I -->|"F"| K;
M --> P;
P -->|"T"| Q;
Q --> R;
P -->|"F"| R;
R --> S;
U --> AD;
AD -->|"T"| AE;
AD -->|"F"| AF;
AE --> AG;
AF --> AG;
AI --> AN;
AP --> AT;
AN -->|"F"| AT;
AT --> B;
E --> F;
F --> H;
H --> G;
J --> L;
K --> L;
L --> N;
N -->|"T"| O;
O --> M;
N -->|"F"| M;
S --> T;
W --> U;
T --> V;
V --> X;
X -->|"F"| Y;
Y -->|"T"| Z;
Y -->|"F"| AA;
AA -->|"T"| AB;
AA -->|"F"| AC;
X -->|"T"| W;
Z --> W;
AB --> W;
AC --> W;
AG --> AH;
AH --> AJ;
AJ -->|"T"| AK;
AK -->|"T"| AL;
AL --> AM;
AK -->|"F"| AM;
AM --> AI;
AJ -->|"F"| AI;
AN -->|"T"| AO;
AO --> AQ;
AQ -->|"T"| AR;
AR -->|"T"| AS;
AS --> AP;
AR -->|"F"| AP;
AQ -->|"F"| AP;
```

## `prepare_next_tasks`

```mermaid
flowchart TD;
A("Begin: prepare_next_tasks");
B("End: prepare_next_tasks");
C["..."];
A --> C;
C --> B;
```

## `prepare_next_tasks`

```mermaid
flowchart TD;
A("Begin: prepare_next_tasks");
B("End: prepare_next_tasks");
C["..."];
A --> C;
C --> B;
```

## `prepare_next_tasks`

```mermaid
flowchart TD;
A("Begin: prepare_next_tasks");
B("End: prepare_next_tasks");
C["'Prepare the set of tasks that will make up the next Pregel step.\n\n    Args:\n        checkpoint: The current checkpoint.\n        pending_writes: The list of pending writes.\n        processes: The mapping of process names to PregelNode instances.\n        channels: The mapping of channel names to BaseChannel instances.\n        managed: The mapping of managed value names to functions.\n        config: The runnable configuration.\n        step: The current step.\n        for_execution: Whether the tasks are being prepared for execution.\n        store: An instance of BaseStore to make it available for usage within tasks.\n        checkpointer: Checkpointer instance used for saving checkpoints.\n        manager: The parent run manager to use for the tasks.\n        trigger_to_nodes: Optional: Mapping of channel names to the set of nodes\n            that are can be triggered by that channel.\n        updated_channels: Optional. Set of channel names that have been updated during\n            the previous step. Using in conjunction with trigger_to_nodes to speed\n            up the process of determining which nodes should be triggered in the next\n            step.\n\n    Returns:\n        A dictionary of tasks to be executed. The keys are the task ids and the values\n        are the tasks themselves. This is the union of all PUSH tasks (Sends)\n        and PULL tasks (nodes triggered by edges).\n    '"];
D["checkpoint_id_bytes = binascii.unhexlify(checkpoint['id'].replace('-', ''))"];
E["null_version = checkpoint_null_version(checkpoint)"];
F["tasks: list[Union[PregelTask, PregelExecutableTask]] = []"];
K{"if: updated_channels and trigger_to_nodes ?"};
L["triggered_nodes: set[str] = set()"];
Q["candidate_nodes: Iterable[str] = sorted(triggered_nodes)"];
R{"if: not checkpoint['channel_versions'] ?"};
S["candidate_nodes = ()"];
T["candidate_nodes = processes.keys()"];
Y("return: {t.id: t for t in tasks}");
subgraph "Begin: for (idx, _) in enumerate(checkpoint['pending_sends'])"
G[/"Begin: for (idx, _) in enumerate(checkpoint['pending_sends'])"\];
H[\"End: for (idx, _) in enumerate(checkpoint['pending_sends'])"/];
I{"if: (task := prepare_single_task((PUSH, idx), None, checkpoint=checkpoint, checkpoint_id_bytes=checkpoint_id_bytes, checkpoint_null_version=null_version, pending_writes=pending_writes, processes=processes, channels=channels, managed=managed, config=config, step=step, for_execution=for_execution, store=store, checkpointer=checkpointer, manager=manager)) ?"};
J["tasks.append(task)"];
end
subgraph "Begin: for channel in updated_channels"
M[/"Begin: for channel in updated_channels"\];
N[\"End: for channel in updated_channels"/];
O{"if: (node_ids := trigger_to_nodes.get(channel)) ?"};
P["triggered_nodes.update(node_ids)"];
end
subgraph "Begin: for name in candidate_nodes"
U[/"Begin: for name in candidate_nodes"\];
V[\"End: for name in candidate_nodes"/];
W{"if: (task := prepare_single_task((PULL, name), None, checkpoint=checkpoint, checkpoint_id_bytes=checkpoint_id_bytes, checkpoint_null_version=null_version, pending_writes=pending_writes, processes=processes, channels=channels, managed=managed, config=config, step=step, for_execution=for_execution, store=store, checkpointer=checkpointer, manager=manager)) ?"};
X["tasks.append(task)"];
end
A --> C;
C --> D;
D --> E;
E --> F;
H --> K;
K -->|"T"| L;
N --> Q;
K -->|"F"| R;
R -->|"T"| S;
R -->|"F"| T;
V --> Y;
Y --> B;
F --> G;
G --> I;
I -->|"T"| J;
J --> H;
I -->|"F"| H;
L --> M;
M --> O;
O -->|"T"| P;
P --> N;
O -->|"F"| N;
Q --> U;
S --> U;
T --> U;
U --> W;
W -->|"T"| X;
X --> V;
W -->|"F"| V;
```

## `prepare_single_task`

```mermaid
flowchart TD;
A("Begin: prepare_single_task");
B("End: prepare_single_task");
C["'Prepares a single task for the next Pregel step, given a task path, which\n    uniquely identifies a PUSH or PULL task within the graph.'"];
D["configurable = config.get(CONF, {})"];
E["parent_ns = configurable.get(CONFIG_KEY_CHECKPOINT_NS, '')"];
F["task_id_func = _xxhash_str if checkpoint['v'] > 1 else _uuid5_str"];
G{"if: task_path[0] == PUSH and isinstance(task_path[-1], Call) ?"};
H["task_path_t = cast(tuple[str, tuple, int, str, Call], task_path)"];
I["call = task_path_t[-1]"];
J["proc_ = get_runnable_for_task(call.func)"];
K["name = proc_.name"];
L{"if: name is None ?"};
M("raise ValueError('`call` functions must have a `__name__` attribute')");
N["triggers: Sequence[str] = PUSH_TRIGGER"];
O["checkpoint_ns = f'{parent_ns}{NS_SEP}{name}' if parent_ns else name"];
P["task_id = task_id_func(checkpoint_id_bytes, checkpoint_ns, str(step), name, PUSH, task_path_str(task_path[1]), str(task_path[2]))"];
Q["task_checkpoint_ns = f'{checkpoint_ns}:{task_id}'"];
R["metadata = {'langgraph_step': step, 'langgraph_node': name, 'langgraph_triggers': triggers, 'langgraph_path': task_path[:3], 'langgraph_checkpoint_ns': task_checkpoint_ns}"];
S{"if: task_id_checksum is not None ?"};
T{"if: for_execution ?"};
U["writes: deque[tuple[str, Any]] = deque()"];
V("return: PregelExecutableTask(name, call.input, proc_, writes, patch_config(merge_configs(config, {'metadata': metadata}), run_name=name, callbacks=call.callbacks or (manager.get_child(f'graph:step:{step}') if manager else None), configurable={CONFIG_KEY_TASK_ID: task_id, CONFIG_KEY_SEND: partial(local_write, writes.extend, processes.keys()), CONFIG_KEY_READ: partial(local_read, step, checkpoint, channels, managed, PregelTaskWrites(task_path[:3], name, writes, triggers), config), CONFIG_KEY_STORE: store or configurable.get(CONFIG_KEY_STORE), CONFIG_KEY_CHECKPOINTER: checkpointer or configurable.get(CONFIG_KEY_CHECKPOINTER), CONFIG_KEY_CHECKPOINT_MAP: {**configurable.get(CONFIG_KEY_CHECKPOINT_MAP, {}), parent_ns: checkpoint['id']}, CONFIG_KEY_CHECKPOINT_ID: None, CONFIG_KEY_CHECKPOINT_NS: task_checkpoint_ns, CONFIG_KEY_SCRATCHPAD: _scratchpad(config[CONF].get(CONFIG_KEY_SCRATCHPAD), pending_writes, task_id)}), triggers, call.retry, None, task_id, task_path[:3])");
W("return: PregelTask(task_id, name, task_path[:3])");
X{"if: task_path[0] == PUSH ?"};
Y{"if: len(task_path) == 2 ?"};
Z["idx = cast(int, task_path[1])"];
AA{"if: idx >= len(checkpoint['pending_sends']) ?"};
AB("return: ");
AC["packet = checkpoint['pending_sends'][idx]"];
AD{"if: not isinstance(packet, Send) ?"};
AE["logger.warning(f'Ignoring invalid packet type {type(packet)} in pending sends')"];
AF("return: ");
AG{"if: packet.node not in processes ?"};
AH["logger.warning(f'Ignoring unknown node name {packet.node} in pending sends')"];
AI("return: ");
AJ["triggers = PUSH_TRIGGER"];
AK["checkpoint_ns = f'{parent_ns}{NS_SEP}{packet.node}' if parent_ns else packet.node"];
AL["task_id = task_id_func(checkpoint_id_bytes, checkpoint_ns, str(step), packet.node, PUSH, str(idx))"];
AM["logger.warning(f'Ignoring invalid PUSH task path {task_path}')"];
AN("return: ");
AO["task_checkpoint_ns = f'{checkpoint_ns}:{task_id}'"];
AP["metadata = {'langgraph_step': step, 'langgraph_node': packet.node, 'langgraph_triggers': triggers, 'langgraph_path': task_path[:3], 'langgraph_checkpoint_ns': task_checkpoint_ns}"];
AQ{"if: task_id_checksum is not None ?"};
AR{"if: for_execution ?"};
AS["proc = processes[packet.node]"];
AT{"if: (node := proc.node) ?"};
AU{"if: proc.metadata ?"};
AV["metadata.update(proc.metadata)"];
AW["writes = deque()"];
AX("return: PregelExecutableTask(packet.node, packet.arg, node, writes, patch_config(merge_configs(config, {'metadata': metadata, 'tags': proc.tags}), run_name=packet.node, callbacks=manager.get_child(f'graph:step:{step}') if manager else None, configurable={CONFIG_KEY_TASK_ID: task_id, CONFIG_KEY_SEND: partial(local_write, writes.extend, processes.keys()), CONFIG_KEY_READ: partial(local_read, step, checkpoint, channels, managed, PregelTaskWrites(task_path[:3], packet.node, writes, triggers), config), CONFIG_KEY_STORE: store or configurable.get(CONFIG_KEY_STORE), CONFIG_KEY_CHECKPOINTER: checkpointer or configurable.get(CONFIG_KEY_CHECKPOINTER), CONFIG_KEY_CHECKPOINT_MAP: {**configurable.get(CONFIG_KEY_CHECKPOINT_MAP, {}), parent_ns: checkpoint['id']}, CONFIG_KEY_CHECKPOINT_ID: None, CONFIG_KEY_CHECKPOINT_NS: task_checkpoint_ns, CONFIG_KEY_SCRATCHPAD: _scratchpad(config[CONF].get(CONFIG_KEY_SCRATCHPAD), pending_writes, task_id), CONFIG_KEY_PREVIOUS: checkpoint['channel_values'].get(PREVIOUS, None)}), triggers, proc.retry_policy, None, task_id, task_path[:3], writers=proc.flat_writers, subgraphs=proc.subgraphs)");
AY("return: PregelTask(task_id, packet.node, task_path[:3])");
AZ{"if: task_path[0] == PULL ?"};
BA["name = cast(str, task_path[1])"];
BB{"if: name not in processes ?"};
BC("return: ");
BD["proc = processes[name]"];
BE{"if: checkpoint_null_version is None ?"};
BF("return: ");
BG{"if: _triggers(channels, checkpoint['channel_versions'], checkpoint['versions_seen'].get(name), checkpoint_null_version, proc) ?"};
BH["triggers = tuple(sorted(proc.triggers))"];
BL{"except StopIteration ?"};
BM("return: ");
BN{"except Exception as exc ?"};
BO{"if: SUPPORTS_EXC_NOTES ?"};
BP["exc.add_note(fBefore task with name '{name}' and path '{task_path[:3]}')"];
BQ("raise ");
BR["checkpoint_ns = f'{parent_ns}{NS_SEP}{name}' if parent_ns else name"];
BS["task_id = task_id_func(checkpoint_id_bytes, checkpoint_ns, str(step), name, PULL, *triggers)"];
BT["task_checkpoint_ns = f'{checkpoint_ns}{NS_END}{task_id}'"];
BU["metadata = {'langgraph_step': step, 'langgraph_node': name, 'langgraph_triggers': triggers, 'langgraph_path': task_path[:3], 'langgraph_checkpoint_ns': task_checkpoint_ns}"];
BV{"if: task_id_checksum is not None ?"};
BW{"if: for_execution ?"};
BX{"if: (node := proc.node) ?"};
BY{"if: proc.metadata ?"};
BZ["metadata.update(proc.metadata)"];
CA["writes = deque()"];
CB("return: PregelExecutableTask(name, val, node, writes, patch_config(merge_configs(config, {'metadata': metadata, 'tags': proc.tags}), run_name=name, callbacks=manager.get_child(f'graph:step:{step}') if manager else None, configurable={CONFIG_KEY_TASK_ID: task_id, CONFIG_KEY_SEND: partial(local_write, writes.extend, tuple(processes.keys())), CONFIG_KEY_READ: partial(local_read, step, checkpoint, channels, managed, PregelTaskWrites(task_path[:3], name, writes, triggers), config), CONFIG_KEY_STORE: store or configurable.get(CONFIG_KEY_STORE), CONFIG_KEY_CHECKPOINTER: checkpointer or configurable.get(CONFIG_KEY_CHECKPOINTER), CONFIG_KEY_CHECKPOINT_MAP: {**configurable.get(CONFIG_KEY_CHECKPOINT_MAP, {}), parent_ns: checkpoint['id']}, CONFIG_KEY_CHECKPOINT_ID: None, CONFIG_KEY_CHECKPOINT_NS: task_checkpoint_ns, CONFIG_KEY_SCRATCHPAD: _scratchpad(config[CONF].get(CONFIG_KEY_SCRATCHPAD), pending_writes, task_id), CONFIG_KEY_PREVIOUS: checkpoint['channel_values'].get(PREVIOUS, None)}), triggers, proc.retry_policy, None, task_id, task_path[:3], writers=proc.flat_writers, subgraphs=proc.subgraphs)");
CC("return: PregelTask(task_id, name, task_path[:3])");
subgraph "Begin: try"
BI[/"Begin: try"\];
BJ[\"End: try"/];
BK["val = next(_proc_input(proc, managed, channels, for_execution=for_execution))"];
end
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
L -->|"T"| M;
L -->|"F"| N;
N --> O;
O --> P;
P --> Q;
Q --> R;
R --> S;
S -->|"T"| T;
S -->|"F"| T;
T -->|"T"| U;
U --> V;
T -->|"F"| W;
G -->|"F"| X;
X -->|"T"| Y;
Y -->|"T"| Z;
Z --> AA;
AA -->|"T"| AB;
AA -->|"F"| AC;
AC --> AD;
AD -->|"T"| AE;
AE --> AF;
AD -->|"F"| AG;
AG -->|"T"| AH;
AH --> AI;
AG -->|"F"| AJ;
AJ --> AK;
AK --> AL;
Y -->|"F"| AM;
AM --> AN;
AL --> AO;
AO --> AP;
AP --> AQ;
AQ -->|"T"| AR;
AQ -->|"F"| AR;
AR -->|"T"| AS;
AS --> AT;
AT -->|"T"| AU;
AU -->|"T"| AV;
AV --> AW;
AU -->|"F"| AW;
AW --> AX;
AR -->|"F"| AY;
X -->|"F"| AZ;
AZ -->|"T"| BA;
BA --> BB;
BB -->|"T"| BC;
BB -->|"F"| BD;
BD --> BE;
BE -->|"T"| BF;
BE -->|"F"| BG;
BG -->|"T"| BH;
BJ --> BL;
BL -->|"T"| BM;
BL -->|"F"| BN;
BN -->|"T"| BO;
BO -->|"T"| BP;
BP --> BQ;
BO -->|"F"| BQ;
BN -->|"F"| BR;
BR --> BS;
BS --> BT;
BT --> BU;
BU --> BV;
BV -->|"T"| BW;
BV -->|"F"| BW;
BW -->|"T"| BX;
BX -->|"T"| BY;
BY -->|"T"| BZ;
BZ --> CA;
BY -->|"F"| CA;
CA --> CB;
BW -->|"F"| CC;
V --> B;
W --> B;
AX --> B;
AT -->|"F"| B;
AY --> B;
CB --> B;
BX -->|"F"| B;
CC --> B;
BG -->|"F"| B;
AZ -->|"F"| B;
BH --> BI;
BI --> BK;
BK --> BJ;
```

## `checkpoint_null_version`

```mermaid
flowchart TD;
A("Begin: checkpoint_null_version");
B("End: checkpoint_null_version");
C["'Get the null version for the checkpoint, if available.'"];
G("return: None");
subgraph "Begin: for version in checkpoint['channel_versions'].values()"
D[/"Begin: for version in checkpoint['channel_versions'].values()"\];
E[\"End: for version in checkpoint['channel_versions'].values()"/];
F("return: type(version)()");
end
A --> C;
E --> G;
G --> B;
C --> D;
D --> F;
F --> E;
```

## `_triggers`

```mermaid
flowchart TD;
A("Begin: _triggers");
B("End: _triggers");
C{"if: seen is None ?"};
L("return: EMPTY_SEQ");
subgraph "Begin: for chan in proc.triggers"
D[/"Begin: for chan in proc.triggers"\];
E[\"End: for chan in proc.triggers"/];
F{"if: channels[chan].is_available() ?"};
G("return: (chan,)");
end
subgraph "Begin: for chan in proc.triggers"
H[/"Begin: for chan in proc.triggers"\];
I[\"End: for chan in proc.triggers"/];
J{"if: channels[chan].is_available() and versions.get(chan, null_version) > seen.get(chan, null_version) ?"};
K("return: (chan,)");
end
A --> C;
E --> L;
I --> L;
L --> B;
C -->|"T"| D;
D --> F;
F -->|"T"| G;
G --> E;
F -->|"F"| E;
C -->|"F"| H;
H --> J;
J -->|"T"| K;
K --> I;
J -->|"F"| I;
```

## `_scratchpad`

```mermaid
flowchart TD;
A("Begin: _scratchpad");
B("End: _scratchpad");
C["null_resume_write = next((w for w in pending_writes if w[0] == NULL_TASK_ID and w[1] == RESUME), None)"];
D{"if: null_resume_write is None ?"};
E{"if: parent_scratchpad is not None ?"};
F("return: parent_scratchpad.get_null_resume(consume)");
G("return: None");
H{"if: consume ?"};
M{"except ValueError ?"};
N("return: None");
O("return: null_resume_write[2]");
P("return: PregelScratchpad(call_counter=itertools.count(0).__next__, interrupt_counter=itertools.count(0).__next__, resume=next((w[2] for w in pending_writes if w[0] == task_id and w[1] == RESUME), []), get_null_resume=get_null_resume, subgraph_counter=itertools.count(0).__next__)");
subgraph "Begin: try"
I[/"Begin: try"\];
J[\"End: try"/];
K["pending_writes.remove(null_resume_write)"];
L("return: null_resume_write[2]");
end
A --> C;
C --> D;
D -->|"T"| E;
E -->|"T"| F;
E -->|"F"| G;
D -->|"F"| H;
J --> M;
M -->|"T"| N;
M -->|"F"| O;
H -->|"F"| O;
P --> B;
H -->|"T"| I;
I --> K;
K --> L;
L --> J;
```

## `_scratchpad.get_null_resume`

```mermaid
flowchart TD;
A("Begin: _scratchpad.get_null_resume");
B("End: _scratchpad.get_null_resume");
C{"if: null_resume_write is None ?"};
D{"if: parent_scratchpad is not None ?"};
E("return: parent_scratchpad.get_null_resume(consume)");
F("return: None");
G{"if: consume ?"};
L{"except ValueError ?"};
M("return: None");
N("return: null_resume_write[2]");
subgraph "Begin: try"
H[/"Begin: try"\];
I[\"End: try"/];
J["pending_writes.remove(null_resume_write)"];
K("return: null_resume_write[2]");
end
A --> C;
C -->|"T"| D;
D -->|"T"| E;
D -->|"F"| F;
C -->|"F"| G;
I --> L;
L -->|"T"| M;
L -->|"F"| N;
G -->|"F"| N;
N --> B;
G -->|"T"| H;
H --> J;
J --> K;
K --> I;
```

## `_proc_input`

```mermaid
flowchart TD;
A("Begin: _proc_input");
B("End: _proc_input");
C["Prepare input for a PULL task, based on the process's channels and triggers."];
D{"if: isinstance(proc.channels, dict) ?"};
S{"except EmptyChannelError ?"};
T("return: ");
U{"if: isinstance(proc.channels, list) ?"};
AC("raise RuntimeError('Invalid channels type, expected list or dict, got {proc.channels}')");
AD{"if: for_execution and proc.mapper is not None ?"};
AE["val = proc.mapper(val)"];
AF["(yield val)"];
subgraph "Begin: try"
E[/"Begin: try"\];
F[\"End: try"/];
G["val: dict[str, Any] = {}"];
subgraph "Begin: for (k, chan) in proc.channels.items()"
H[/"Begin: for (k, chan) in proc.channels.items()"\];
I[\"End: for (k, chan) in proc.channels.items()"/];
J{"if: chan in proc.triggers ?"};
K["val[k] = read_channel(channels, chan, catch=False)"];
L{"if: chan in channels ?"};
P{"except EmptyChannelError ?"};
Q["continue"];
R["val[k] = managed[k]()"];
subgraph "Begin: try"
M[/"Begin: try"\];
N[\"End: try"/];
O["val[k] = read_channel(channels, chan, catch=False)"];
end
end
end
subgraph "Begin: for chan in proc.channels"
V[/"Begin: for chan in proc.channels"\];
W[\"End: for chan in proc.channels"/];
AB{"except EmptyChannelError ?"};
subgraph "Begin: try"
X[/"Begin: try"\];
Y[\"End: try"/];
Z["val = read_channel(channels, chan, catch=False)"];
AA["break"];
end
end
A --> C;
C --> D;
F --> S;
S -->|"T"| T;
D -->|"F"| U;
U -->|"F"| AC;
S -->|"F"| AD;
W --> AD;
AD -->|"T"| AE;
AE --> AF;
AD -->|"F"| AF;
AF --> B;
D -->|"T"| E;
E --> G;
I --> F;
G --> H;
H --> J;
J -->|"T"| K;
J -->|"F"| L;
N --> P;
P -->|"T"| Q;
Q --> H;
L -->|"F"| R;
K --> I;
Q --> I;
P -->|"F"| I;
R --> I;
L -->|"T"| M;
M --> O;
O --> N;
U -->|"T"| V;
Y --> AB;
AB -->|"T"| W;
AB -->|"F"| W;
V --> X;
X --> Z;
Z --> AA;
AA --> Y;
```

## `_uuid5_str`

```mermaid
flowchart TD;
A("Begin: _uuid5_str");
B("End: _uuid5_str");
C["'Generate a UUID from the SHA-1 hash of a namespace and str parts.'"];
D["sha = sha1(namespace, usedforsecurity=False)"];
E["sha.update(b''.join(p.encode() for p in parts))"];
F["hex = sha.hexdigest()"];
G("return: f'{hex[:8]}-{hex[8:12]}-{hex[12:16]}-{hex[16:20]}-{hex[20:32]}'");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `_xxhash_str`

```mermaid
flowchart TD;
A("Begin: _xxhash_str");
B("End: _xxhash_str");
C["'Generate a UUID from the XXH3 hash of a namespace and str parts.'"];
D["hex = xxh3_128_hexdigest(namespace + b''.join(p.encode() for p in parts))"];
E("return: f'{hex[:8]}-{hex[8:12]}-{hex[12:16]}-{hex[16:20]}-{hex[20:32]}'");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `task_path_str`

```mermaid
flowchart TD;
A("Begin: task_path_str");
B("End: task_path_str");
C["'Generate a string representation of the task path.'"];
D("return: f"~{', '.join(task_path_str(x) for x in tup)}" if isinstance(tup, (tuple, list)) else f'{tup:010d}' if isinstance(tup, int) else str(tup)");
A --> C;
C --> D;
D --> B;
```

## `_no_op_stream_writer`

```mermaid
flowchart TD;
A("Begin: _no_op_stream_writer");
B("End: _no_op_stream_writer");
A --> B;
```

## `get_config`

```mermaid
flowchart TD;
A("Begin: get_config");
B("End: get_config");
C{"if: sys.version_info < (3, 11) ?"};
H{"except RuntimeError ?"};
I{"if: (var_config := var_child_runnable_config.get()) ?"};
J("return: var_config");
K("raise RuntimeError('Called get_config outside of a runnable context')");
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F{"if: asyncio.current_task() ?"};
G("raise RuntimeError('Python 3.11 or later required to use this in an async context')");
end
A --> C;
E --> H;
H -->|"T"| I;
H -->|"F"| I;
C -->|"F"| I;
I -->|"T"| J;
I -->|"F"| K;
J --> B;
K --> B;
C -->|"T"| D;
D --> F;
F -->|"T"| G;
G --> E;
F -->|"F"| E;
```

## `get_store`

```mermaid
flowchart TD;
A("Begin: get_store");
B("End: get_store");
C["'Access LangGraph store from inside a graph node or entrypoint task at runtime.\n\n    Can be called from inside any [StateGraph][langgraph.graph.StateGraph] node or\n    functional API [task][langgraph.func.task], as long as the StateGraph or the [entrypoint][langgraph.func.entrypoint]\n    was initialized with a store, e.g.:\n\n    ```python\n    # with StateGraph\n    graph = (\n        StateGraph(...)\n        ...\n        .compile(store=store)\n    )\n\n    # or with entrypoint\n    @entrypoint(store=store)\n    def workflow(inputs):\n        ...\n    ```\n\n    !!! warning Async with Python < 3.11\n\n        If you are using Python < 3.11 and are running LangGraph asynchronously,\n        `get_store()` won\'t work since it uses [contextvar](https://docs.python.org/3/library/contextvars.html) propagation (only available in [Python >= 3.11](https://docs.python.org/3/library/asyncio-task.html#asyncio.create_task)).\n\n\n    Example: Using with StateGraph\n        ```python\n        from typing_extensions import TypedDict\n        from langgraph.graph import StateGraph, START\n        from langgraph.store.memory import InMemoryStore\n        from langgraph.config import get_store\n\n        store = InMemoryStore()\n        store.put((values,), foo, {bar: 2})\n\n        class State(TypedDict):\n            foo: int\n\n        def my_node(state: State):\n            my_store = get_store()\n            stored_value = my_store.get((values,), foo).value[bar]\n            return {foo: stored_value + 1}\n\n        graph = (\n            StateGraph(State)\n            .add_node(my_node)\n            .add_edge(START, my_node)\n            .compile(store=store)\n        )\n\n        graph.invoke({foo: 1})\n        ```\n\n        ```pycon\n        {\'foo\': 3}\n        ```\n\n    Example: Using with functional API\n        ```python\n        from langgraph.func import entrypoint, task\n        from langgraph.store.memory import InMemoryStore\n        from langgraph.config import get_store\n\n        store = InMemoryStore()\n        store.put((values,), foo, {bar: 2})\n\n        @task\n        def my_task(value: int):\n            my_store = get_store()\n            stored_value = my_store.get((values,), foo).value[bar]\n            return stored_value + 1\n\n        @entrypoint(store=store)\n        def workflow(value: int):\n            return my_task(value).result()\n\n        workflow.invoke(1)\n        ```\n\n        ```pycon\n        3\n        ```\n    '"];
D["config = get_config()"];
E("return: config[CONF][CONFIG_KEY_STORE]");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `get_stream_writer`

```mermaid
flowchart TD;
A("Begin: get_stream_writer");
B("End: get_stream_writer");
C["'Access LangGraph [StreamWriter][langgraph.types.StreamWriter] from inside a graph node or entrypoint task at runtime.\n\n    Can be called from inside any [StateGraph][langgraph.graph.StateGraph] node or\n    functional API [task][langgraph.func.task].\n\n    !!! warning Async with Python < 3.11\n\n        If you are using Python < 3.11 and are running LangGraph asynchronously,\n        `get_stream_writer()` won\'t work since it uses [contextvar](https://docs.python.org/3/library/contextvars.html) propagation (only available in [Python >= 3.11](https://docs.python.org/3/library/asyncio-task.html#asyncio.create_task)).\n\n    Example: Using with StateGraph\n        ```python\n        from typing_extensions import TypedDict\n        from langgraph.graph import StateGraph, START\n        from langgraph.config import get_stream_writer\n\n        class State(TypedDict):\n            foo: int\n\n        def my_node(state: State):\n            my_stream_writer = get_stream_writer()\n            my_stream_writer({custom_data: Hello!})\n            return {foo: state[foo] + 1}\n\n        graph = (\n            StateGraph(State)\n            .add_node(my_node)\n            .add_edge(START, my_node)\n            .compile(store=store)\n        )\n\n        for chunk in graph.stream({foo: 1}, stream_mode=custom):\n            print(chunk)\n        ```\n\n        ```pycon\n        {\'custom_data\': \'Hello!\'}\n        ```\n\n    Example: Using with functional API\n        ```python\n        from langgraph.func import entrypoint, task\n        from langgraph.config import get_stream_writer\n\n        @task\n        def my_task(value: int):\n            my_stream_writer = get_stream_writer()\n            my_stream_writer({custom_data: Hello!})\n            return value + 1\n\n        @entrypoint(store=store)\n        def workflow(value: int):\n            return my_task(value).result()\n\n        for chunk in workflow.stream(1, stream_mode=custom):\n            print(chunk)\n        ```\n\n        ```pycon\n        {\'custom_data\': \'Hello!\'}\n        ```\n    '"];
D["config = get_config()"];
E("return: config[CONF].get(CONFIG_KEY_STREAM_WRITER, _no_op_stream_writer)");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `SchemaCoercionMapper.__new__`

```mermaid
flowchart TD;
A("Begin: SchemaCoercionMapper.__new__");
B("End: SchemaCoercionMapper.__new__");
C{"if: schema not in _cache ?"};
D["_cache[schema] = {}"];
E{"if: max_depth in _cache[schema] ?"};
F("return: _cache[schema][max_depth]");
G["inst = super().__new__(cls)"];
H["_cache[schema][max_depth] = inst"];
I("return: inst");
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
G --> H;
H --> I;
I --> B;
```

## `SchemaCoercionMapper.__init__`

```mermaid
flowchart TD;
A("Begin: SchemaCoercionMapper.__init__");
B("End: SchemaCoercionMapper.__init__");
C{"if: hasattr(self, '_inited') ?"};
D("return: ");
E["self._inited = True"];
F["self.schema = schema"];
G["self.type_hints = type_hints if type_hints is not None else get_type_hints(schema, localns={schema.__name__: schema})"];
H["self.max_depth = max_depth"];
I{"if: issubclass(schema, BaseModel) ?"};
J["self._fields = {n: self.type_hints.get(n, f.annotation) for n, f in schema.model_fields.items()}"];
K["self._construct: Callable[..., Any] = schema.model_construct"];
L{"if: issubclass(schema, BaseModelV1) ?"};
M["self._fields = {n: self.type_hints.get(n, f.annotation) for n, f in schema.__fields__.items()}"];
N["self._construct = schema.construct"];
O("raise TypeError('Schema is neither valid Pydantic v1 nor v2 model.')");
P["self._field_coercers: Optional[dict[str, Callable[[Any, Any], Any]]] = None"];
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> F;
F --> G;
G --> H;
H --> I;
I -->|"T"| J;
J --> K;
I -->|"F"| L;
L -->|"T"| M;
M --> N;
L -->|"F"| O;
K --> P;
N --> P;
P --> B;
```

## `SchemaCoercionMapper.__call__`

```mermaid
flowchart TD;
A("Begin: SchemaCoercionMapper.__call__");
B("End: SchemaCoercionMapper.__call__");
C("return: self.coerce(input_data, depth)");
A --> C;
C --> B;
```

## `SchemaCoercionMapper.coerce`

```mermaid
flowchart TD;
A("Begin: SchemaCoercionMapper.coerce");
B("End: SchemaCoercionMapper.coerce");
C{"if: depth is None ?"};
D["depth = self.max_depth"];
E{"if: not isinstance(input_data, dict) or depth <= 0 ?"};
F("return: input_data");
G["processed = {}"];
H{"if: self._field_coercers is None ?"};
I["self._field_coercers = {n: self._build_coercer(t, depth - 1) for n, t in self._fields.items()}"];
N("return: self._construct(**processed)");
subgraph "Begin: for (k, v) in input_data.items()"
J[/"Begin: for (k, v) in input_data.items()"\];
K[\"End: for (k, v) in input_data.items()"/];
L["fn = self._field_coercers.get(k)"];
M["processed[k] = fn(v, depth - 1) if fn else v"];
end
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
G --> H;
H -->|"T"| I;
K --> N;
N --> B;
I --> J;
H -->|"F"| J;
J --> L;
L --> M;
M --> K;
```

## `SchemaCoercionMapper._build_coercer`

```mermaid
flowchart TD;
A("Begin: SchemaCoercionMapper._build_coercer");
B("End: SchemaCoercionMapper._build_coercer");
C{"if: depth == 0 ?"};
D("return: self._passthrough");
E["origin = get_origin(field_type)"];
F{"if: origin is Annotated ?"};
G["(real_type, *_) = get_args(field_type)"];
H["sub = self._build_coercer(real_type, depth - 1)"];
I("return: lambda v, d: sub(v, d)");
J{"if: isclass(field_type) ?"};
K["is_class_ = True"];
O{"except TypeError ?"};
P["is_class_ = False"];
Q["is_base_model = False"];
R{"if: is_base_model ?"};
S["mapper = SchemaCoercionMapper(field_type, max_depth=depth - 1)"];
T("return: lambda v, d: mapper.coerce(v, d) if isinstance(v, dict) else v");
U{"if: is_class_ and issubclass(field_type, BaseModelV1) ?"};
V["mapper = SchemaCoercionMapper(field_type, max_depth=depth - 1)"];
W("return: lambda v, d: mapper.coerce(v, d) if isinstance(v, dict) else v");
X{"if: origin is list or field_type is list ?"};
Y["args = get_args(field_type)"];
Z{"if: len(args) != 1 ?"};
AA("return: lambda v, d: v");
AB["sub = self._build_coercer(args[0], depth - 1)"];
AC{"if: not isinstance(v, (list, tuple)) ?"};
AD("return: v");
AE("return: [sub(x, d - 1) for x in v]");
AF("return: list_coercer");
AG{"if: origin is set or field_type is set ?"};
AH["args = get_args(field_type)"];
AI{"if: len(args) != 1 ?"};
AJ("return: lambda v, d: v");
AK["sub = self._build_coercer(args[0], depth - 1)"];
AL{"if: not isinstance(v, (list, tuple, set)) ?"};
AM("return: v");
AN("return: {sub(x, d - 1) for x in v}");
AO("return: set_coercer");
AP{"if: origin is dict or field_type is dict ?"};
AQ["args = get_args(field_type)"];
AR{"if: len(args) != 2 ?"};
AS{"if: not isinstance(v, dict) ?"};
AT{"if: throw ?"};
AU("raise TypeError('Expected dict, got %s' % type(v))");
AV("return: v");
AW("return: dict_coercer");
AX["k_sub = self._build_coercer(args[0], depth - 1)"];
AY["v_sub = self._build_coercer(args[1], depth - 1)"];
AZ{"if: not isinstance(v, dict) ?"};
BA{"if: throw ?"};
BB("raise TypeError('Expected dict, got %s' % type(v))");
BC("return: v");
BD("return: {k_sub(k, d - 1): v_sub(val, d - 1) for k, val in v.items()}");
BE("return: dict_coercer");
BF{"if: origin is tuple ?"};
BG["targs = get_args(field_type)"];
BH{"if: not targs ?"};
BI("return: lambda v, d: v");
BJ["subs = [self._build_coercer(a, depth - 1) for a in targs]"];
BK{"if: not isinstance(v, (list, tuple)) ?"};
BL("return: v");
BM["out = []"];
BQ("return: tuple(out)");
BR("return: tuple_coercer");
BS{"if: origin is Union ?"};
BT["uargs = get_args(field_type)"];
BU["(subs, none_in_union) = ([], False)"];
CA{"if: v is None and none_in_union ?"};
CB("return: None");
CC["err = None"];
CK{"if: err ?"};
CL("raise err");
CM("return: v");
CN("return: union_coercer");
CO("return: self._passthrough");
subgraph "Begin: try"
L[/"Begin: try"\];
M[\"End: try"/];
N["is_base_model = issubclass(field_type, BaseModel)"];
end
subgraph "Begin: for (i, sp) in enumerate(subs)"
BN[/"Begin: for (i, sp) in enumerate(subs)"\];
BO[\"End: for (i, sp) in enumerate(subs)"/];
BP["out.append(sp(v[i] if i < len(v) else None, d - 1))"];
end
subgraph "Begin: for (ix, arg) in enumerate(uargs)"
BV[/"Begin: for (ix, arg) in enumerate(uargs)"\];
BW[\"End: for (ix, arg) in enumerate(uargs)"/];
BX{"if: arg is type(None) ?"};
BY["none_in_union = True"];
BZ["subs.append(self._build_coercer(arg, depth - 1, throw=ix < len(uargs) - 1))"];
end
subgraph "Begin: for sp in subs"
CD[/"Begin: for sp in subs"\];
CE[\"End: for sp in subs"/];
CI{"except TypeError as e ?"};
CJ["err = e"];
subgraph "Begin: try"
CF[/"Begin: try"\];
CG[\"End: try"/];
CH("return: sp(v, d - 1)");
end
end
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> F;
F -->|"T"| G;
G --> H;
H --> I;
F -->|"F"| J;
J -->|"T"| K;
M --> O;
O -->|"T"| P;
P --> Q;
Q --> R;
O -->|"F"| R;
R -->|"T"| S;
S --> T;
R -->|"F"| U;
U -->|"T"| V;
V --> W;
U -->|"F"| X;
J -->|"F"| X;
X -->|"T"| Y;
Y --> Z;
Z -->|"T"| AA;
Z -->|"F"| AB;
AB --> AC;
AC -->|"T"| AD;
AC -->|"F"| AE;
X -->|"F"| AG;
AG -->|"T"| AH;
AH --> AI;
AI -->|"T"| AJ;
AI -->|"F"| AK;
AK --> AL;
AL -->|"T"| AM;
AL -->|"F"| AN;
AG -->|"F"| AP;
AP -->|"T"| AQ;
AQ --> AR;
AR -->|"T"| AS;
AS -->|"T"| AT;
AT -->|"T"| AU;
AT -->|"F"| AV;
AS -->|"F"| AV;
AR -->|"F"| AX;
AX --> AY;
AY --> AZ;
AZ -->|"T"| BA;
BA -->|"T"| BB;
BA -->|"F"| BC;
AZ -->|"F"| BD;
AP -->|"F"| BF;
BF -->|"T"| BG;
BG --> BH;
BH -->|"T"| BI;
BH -->|"F"| BJ;
BJ --> BK;
BK -->|"T"| BL;
BK -->|"F"| BM;
BO --> BQ;
BF -->|"F"| BS;
BS -->|"T"| BT;
BT --> BU;
BW --> CA;
CA -->|"T"| CB;
CA -->|"F"| CC;
CE --> CK;
CK -->|"T"| CL;
CK -->|"F"| CM;
BS -->|"F"| CO;
CO --> B;
K --> L;
L --> N;
N --> M;
BM --> BN;
BN --> BP;
BP --> BO;
BU --> BV;
BV --> BX;
BX -->|"T"| BY;
BX -->|"F"| BZ;
BY --> BW;
BZ --> BW;
CC --> CD;
CG --> CI;
CI -->|"T"| CJ;
CJ --> CE;
CI -->|"F"| CE;
CD --> CF;
CF --> CH;
CH --> CG;
```

## `SchemaCoercionMapper._build_coercer.list_coercer`

```mermaid
flowchart TD;
A("Begin: SchemaCoercionMapper._build_coercer.list_coercer");
B("End: SchemaCoercionMapper._build_coercer.list_coercer");
C{"if: not isinstance(v, (list, tuple)) ?"};
D("return: v");
E("return: [sub(x, d - 1) for x in v]");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `SchemaCoercionMapper._build_coercer.set_coercer`

```mermaid
flowchart TD;
A("Begin: SchemaCoercionMapper._build_coercer.set_coercer");
B("End: SchemaCoercionMapper._build_coercer.set_coercer");
C{"if: not isinstance(v, (list, tuple, set)) ?"};
D("return: v");
E("return: {sub(x, d - 1) for x in v}");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `SchemaCoercionMapper._build_coercer.dict_coercer`

```mermaid
flowchart TD;
A("Begin: SchemaCoercionMapper._build_coercer.dict_coercer");
B("End: SchemaCoercionMapper._build_coercer.dict_coercer");
C{"if: not isinstance(v, dict) ?"};
D{"if: throw ?"};
E("raise TypeError('Expected dict, got %s' % type(v))");
F("return: v");
A --> C;
C -->|"T"| D;
D -->|"T"| E;
D -->|"F"| F;
C -->|"F"| F;
F --> B;
```

## `SchemaCoercionMapper._build_coercer.dict_coercer`

```mermaid
flowchart TD;
A("Begin: SchemaCoercionMapper._build_coercer.dict_coercer");
B("End: SchemaCoercionMapper._build_coercer.dict_coercer");
C{"if: not isinstance(v, dict) ?"};
D{"if: throw ?"};
E("raise TypeError('Expected dict, got %s' % type(v))");
F("return: v");
G("return: {k_sub(k, d - 1): v_sub(val, d - 1) for k, val in v.items()}");
A --> C;
C -->|"T"| D;
D -->|"T"| E;
D -->|"F"| F;
C -->|"F"| G;
G --> B;
```

## `SchemaCoercionMapper._build_coercer.tuple_coercer`

```mermaid
flowchart TD;
A("Begin: SchemaCoercionMapper._build_coercer.tuple_coercer");
B("End: SchemaCoercionMapper._build_coercer.tuple_coercer");
C{"if: not isinstance(v, (list, tuple)) ?"};
D("return: v");
E["out = []"];
I("return: tuple(out)");
subgraph "Begin: for (i, sp) in enumerate(subs)"
F[/"Begin: for (i, sp) in enumerate(subs)"\];
G[\"End: for (i, sp) in enumerate(subs)"/];
H["out.append(sp(v[i] if i < len(v) else None, d - 1))"];
end
A --> C;
C -->|"T"| D;
C -->|"F"| E;
G --> I;
I --> B;
E --> F;
F --> H;
H --> G;
```

## `SchemaCoercionMapper._build_coercer.union_coercer`

```mermaid
flowchart TD;
A("Begin: SchemaCoercionMapper._build_coercer.union_coercer");
B("End: SchemaCoercionMapper._build_coercer.union_coercer");
C{"if: v is None and none_in_union ?"};
D("return: None");
E["err = None"];
M{"if: err ?"};
N("raise err");
O("return: v");
subgraph "Begin: for sp in subs"
F[/"Begin: for sp in subs"\];
G[\"End: for sp in subs"/];
K{"except TypeError as e ?"};
L["err = e"];
subgraph "Begin: try"
H[/"Begin: try"\];
I[\"End: try"/];
J("return: sp(v, d - 1)");
end
end
A --> C;
C -->|"T"| D;
C -->|"F"| E;
G --> M;
M -->|"T"| N;
M -->|"F"| O;
O --> B;
E --> F;
I --> K;
K -->|"T"| L;
L --> G;
K -->|"F"| G;
F --> H;
H --> J;
J --> I;
```

## `SchemaCoercionMapper._passthrough`

```mermaid
flowchart TD;
A("Begin: SchemaCoercionMapper._passthrough");
B("End: SchemaCoercionMapper._passthrough");
C("return: v");
A --> C;
C --> B;
```

## `_add_messages_wrapper`

```mermaid
flowchart TD;
A("Begin: _add_messages_wrapper");
B("End: _add_messages_wrapper");
C{"if: left is not None and right is not None ?"};
D("return: func(left, right, **kwargs)");
E{"if: left is not None or right is not None ?"};
F["msg = f"Must specify non-null arguments for both 'left' and 'right'. Only received: '{('left' if left else 'right')}'.""];
G("raise ValueError(msg)");
H("return: partial(func, **kwargs)");
I["_add_messages.__doc__ = func.__doc__"];
J("return: cast(Callable[[Messages, Messages], Messages], _add_messages)");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
F --> G;
E -->|"F"| H;
I --> J;
J --> B;
```

## `_add_messages_wrapper._add_messages`

```mermaid
flowchart TD;
A("Begin: _add_messages_wrapper._add_messages");
B("End: _add_messages_wrapper._add_messages");
C{"if: left is not None and right is not None ?"};
D("return: func(left, right, **kwargs)");
E{"if: left is not None or right is not None ?"};
F["msg = f"Must specify non-null arguments for both 'left' and 'right'. Only received: '{('left' if left else 'right')}'.""];
G("raise ValueError(msg)");
H("return: partial(func, **kwargs)");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
F --> G;
E -->|"F"| H;
D --> B;
G --> B;
H --> B;
```

## `add_messages`

```mermaid
flowchart TD;
A("Begin: add_messages");
B("End: add_messages");
C["'Merges two lists of messages, updating existing messages by ID.\n\n    By default, this ensures the state is append-only, unless the\n    new message has the same ID as an existing message.\n\n    Args:\n        left: The base list of messages.\n        right: The list of messages (or single message) to merge\n            into the base list.\n        format: The format to return messages in. If None then messages will be\n            returned as is. If \'langchain-openai\' then messages will be returned as\n            BaseMessage objects with their contents formatted to match OpenAI message\n            format, meaning contents can be string, \'text\' blocks, or \'image_url\' blocks\n            and tool responses are returned as their own ToolMessages.\n\n            **REQUIREMENT**: Must have ``langchain-core>=0.3.11`` installed to use this\n            feature.\n\n    Returns:\n        A new list of messages with the messages from `right` merged into `left`.\n        If a message in `right` has the same ID as a message in `left`, the\n        message from `right` will replace the message from `left`.\n\n    Examples:\n        ```pycon\n        >>> from langchain_core.messages import AIMessage, HumanMessage\n        >>> msgs1 = [HumanMessage(content=Hello, id=1)]\n        >>> msgs2 = [AIMessage(content=Hi there!, id=2)]\n        >>> add_messages(msgs1, msgs2)\n        [HumanMessage(content=\'Hello\', id=\'1\'), AIMessage(content=\'Hi there!\', id=\'2\')]\n\n        >>> msgs1 = [HumanMessage(content=Hello, id=1)]\n        >>> msgs2 = [HumanMessage(content=Hello again, id=1)]\n        >>> add_messages(msgs1, msgs2)\n        [HumanMessage(content=\'Hello again\', id=\'1\')]\n\n        >>> from typing import Annotated\n        >>> from typing_extensions import TypedDict\n        >>> from langgraph.graph import StateGraph\n        >>>\n        >>> class State(TypedDict):\n        ...     messages: Annotated[list, add_messages]\n        ...\n        >>> builder = StateGraph(State)\n        >>> builder.add_node(chatbot, lambda state: {messages: [(assistant, Hello)]})\n        >>> builder.set_entry_point(chatbot)\n        >>> builder.set_finish_point(chatbot)\n        >>> graph = builder.compile()\n        >>> graph.invoke({})\n        {\'messages\': [AIMessage(content=\'Hello\', id=...)]}\n\n        >>> from typing import Annotated\n        >>> from typing_extensions import TypedDict\n        >>> from langgraph.graph import StateGraph, add_messages\n        >>>\n        >>> class State(TypedDict):\n        ...     messages: Annotated[list, add_messages(format=\'langchain-openai\')]\n        ...\n        >>> def chatbot_node(state: State) -> list:\n        ...     return {messages: [\n        ...         {\n        ...             role: user,\n        ...             content: [\n        ...                 {\n        ...                     type: text,\n        ...                     text: Here\'s an image:,\n        ...                     cache_control: {type: ephemeral},\n        ...                 },\n        ...                 {\n        ...                     type: image,\n        ...                     source: {\n        ...                         type: base64,\n        ...                         media_type: image/jpeg,\n        ...                         data: 1234,\n        ...                     },\n        ...                 },\n        ...             ]\n        ...         },\n        ...     ]}\n        >>> builder = StateGraph(State)\n        >>> builder.add_node(chatbot, chatbot_node)\n        >>> builder.set_entry_point(chatbot)\n        >>> builder.set_finish_point(chatbot)\n        >>> graph = builder.compile()\n        >>> graph.invoke({messages: []})\n        {\n            \'messages\': [\n                HumanMessage(\n                    content=[\n                        {type: text, text: Here\'s an image:},\n                        {\n                            type: image_url,\n                            image_url: {url: data:image/jpeg;base64,1234},\n                        },\n                    ],\n                ),\n            ]\n        }\n        ```\n\n    ..versionchanged:: 0.2.61\n\n        Support for \'format=langchain-openai\' flag added.\n    '"];
D{"if: not isinstance(left, list) ?"};
E["left = [left]"];
F{"if: not isinstance(right, list) ?"};
G["right = [right]"];
H["left = [message_chunk_to_message(cast(BaseMessageChunk, m)) for m in convert_to_messages(left)]"];
I["right = [message_chunk_to_message(cast(BaseMessageChunk, m)) for m in convert_to_messages(right)]"];
R["merged = left.copy()"];
S["merged_by_id = {m.id: i for i, m in enumerate(merged)}"];
T["ids_to_remove = set()"];
AF["merged = [m for m in merged if m.id not in ids_to_remove]"];
AG{"if: format == 'langchain-openai' ?"};
AH["merged = _format_messages(merged)"];
AI{"if: format ?"};
AJ["msg = f"Unrecognized format={format!r}. Expected one of 'langchain-openai', None.""];
AK("raise ValueError(msg)");
AL("return: merged");
subgraph "Begin: for m in left"
J[/"Begin: for m in left"\];
K[\"End: for m in left"/];
L{"if: m.id is None ?"};
M["m.id = str(uuid.uuid4())"];
end
subgraph "Begin: for m in right"
N[/"Begin: for m in right"\];
O[\"End: for m in right"/];
P{"if: m.id is None ?"};
Q["m.id = str(uuid.uuid4())"];
end
subgraph "Begin: for m in right"
U[/"Begin: for m in right"\];
V[\"End: for m in right"/];
W{"if: (existing_idx := merged_by_id.get(m.id)) is not None ?"};
X{"if: isinstance(m, RemoveMessage) ?"};
Y["ids_to_remove.add(m.id)"];
Z["ids_to_remove.discard(m.id)"];
AA["merged[existing_idx] = m"];
AB{"if: isinstance(m, RemoveMessage) ?"};
AC("raise ValueError(f"Attempting to delete a message with an ID that doesn't exist ('{m.id}')")");
AD["merged_by_id[m.id] = len(merged)"];
AE["merged.append(m)"];
end
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| F;
F -->|"T"| G;
G --> H;
F -->|"F"| H;
H --> I;
O --> R;
R --> S;
S --> T;
V --> AF;
AF --> AG;
AG -->|"T"| AH;
AG -->|"F"| AI;
AI -->|"T"| AJ;
AJ --> AK;
AH --> AL;
AI -->|"F"| AL;
AL --> B;
I --> J;
J --> L;
L -->|"T"| M;
M --> K;
L -->|"F"| K;
K --> N;
N --> P;
P -->|"T"| Q;
Q --> O;
P -->|"F"| O;
T --> U;
U --> W;
W -->|"T"| X;
X -->|"T"| Y;
X -->|"F"| Z;
Z --> AA;
W -->|"F"| AB;
AB -->|"T"| AC;
AB -->|"F"| AD;
AD --> AE;
Y --> V;
AA --> V;
AE --> V;
```

## `MessageGraph.__init__`

```mermaid
flowchart TD;
A("Begin: MessageGraph.__init__");
B("End: MessageGraph.__init__");
C["super().__init__(Annotated[list[AnyMessage], add_messages])"];
A --> C;
C --> B;
```

## `_format_messages`

```mermaid
flowchart TD;
A("Begin: _format_messages");
B("End: _format_messages");
E{"except ImportError ?"};
F["msg = "Must have langchain-core>=0.3.11 installed to use automatic message formatting (format='langchain-openai'). Please update your langchain-core version or remove the 'format' flag. Returning un-formatted messages.""];
G["warnings.warn(msg)"];
H("return: list(messages)");
subgraph "Begin: try"
C[/"Begin: try"\];
D[\"End: try"/];
end
D --> E;
E -->|"T"| F;
F --> G;
G --> H;
H --> B;
E -->|"F"| B;
A --> C;
C --> D;
```

## `Graph.__init__`

```mermaid
flowchart TD;
A("Begin: Graph.__init__");
B("End: Graph.__init__");
C["self.nodes: dict[str, NodeSpec] = {}"];
D["self.edges = set[tuple[str, str]]()"];
E["self.branches: defaultdict[str, dict[str, Branch]] = defaultdict(dict)"];
F["self.support_multiple_edges = False"];
G["self.compiled = False"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `Graph._all_edges`

```mermaid
flowchart TD;
A("Begin: Graph._all_edges");
B("End: Graph._all_edges");
C("return: self.edges");
A --> C;
C --> B;
```

## `Graph.add_node`

```mermaid
flowchart TD;
A("Begin: Graph.add_node");
B("End: Graph.add_node");
C["..."];
A --> C;
C --> B;
```

## `Graph.add_node`

```mermaid
flowchart TD;
A("Begin: Graph.add_node");
B("End: Graph.add_node");
C["..."];
A --> C;
C --> B;
```

## `Graph.add_node`

```mermaid
flowchart TD;
A("Begin: Graph.add_node");
B("End: Graph.add_node");
C{"if: isinstance(node, str) ?"};
H{"if: self.compiled ?"};
I["logger.warning('Adding a node to a graph that has already been compiled. This will not be reflected in the compiled graph.')"];
J{"if: not isinstance(node, str) ?"};
K["action = node"];
L["node = getattr(action, 'name', getattr(action, '__name__'))"];
M{"if: node is None ?"};
N("raise ValueError('Node name must be provided if action is not a function')");
O{"if: action is None ?"};
P("raise RuntimeError('Expected a function or Runnable action in add_node. Received None.')");
Q{"if: node in self.nodes ?"};
R("raise ValueError(f'Node `{node}` already present.')");
S{"if: node == END or node == START ?"};
T("raise ValueError(f'Node `{node}` is reserved.')");
U["self.nodes[cast(str, node)] = NodeSpec(coerce_to_runnable(action, name=cast(str, node), trace=False), metadata)"];
V("return: self");
subgraph "Begin: for character in (NS_SEP, NS_END)"
D[/"Begin: for character in (NS_SEP, NS_END)"\];
E[\"End: for character in (NS_SEP, NS_END)"/];
F{"if: character in node ?"};
G("raise ValueError(f"'{character}' is a reserved character and is not allowed in the node names.")");
end
A --> C;
E --> H;
C -->|"F"| H;
H -->|"T"| I;
I --> J;
H -->|"F"| J;
J -->|"T"| K;
K --> L;
L --> M;
M -->|"T"| N;
M -->|"F"| O;
J -->|"F"| O;
O -->|"T"| P;
O -->|"F"| Q;
Q -->|"T"| R;
Q -->|"F"| S;
S -->|"T"| T;
S -->|"F"| U;
U --> V;
V --> B;
C -->|"T"| D;
D --> F;
F -->|"T"| G;
G --> E;
F -->|"F"| E;
```

## `Graph.add_edge`

```mermaid
flowchart TD;
A("Begin: Graph.add_edge");
B("End: Graph.add_edge");
C{"if: self.compiled ?"};
D["logger.warning('Adding an edge to a graph that has already been compiled. This will not be reflected in the compiled graph.')"];
E{"if: start_key == END ?"};
F("raise ValueError('END cannot be a start node')");
G{"if: end_key == START ?"};
H("raise ValueError('START cannot be an end node')");
I{"if: not hasattr(self, 'channels') and start_key in set(start for start, _ in self.edges) ?"};
J("raise ValueError(f"Already found path for node '{start_key}'.\nFor multiple edges, use StateGraph with an Annotated state key.")");
K["self.edges.add((start_key, end_key))"];
L("return: self");
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
G -->|"F"| I;
I -->|"T"| J;
I -->|"F"| K;
K --> L;
L --> B;
```

## `Graph.add_conditional_edges`

```mermaid
flowchart TD;
A("Begin: Graph.add_conditional_edges");
B("End: Graph.add_conditional_edges");
C["'Add a conditional edge from the starting node to any number of destination nodes.\n\n        Args:\n            source (str): The starting node. This conditional edge will run when\n                exiting this node.\n            path (Union[Callable, Runnable]): The callable that determines the next\n                node or nodes. If not specifying `path_map` it should return one or\n                more nodes. If it returns END, the graph will stop execution.\n            path_map (Optional[dict[Hashable, str]]): Optional mapping of paths to node\n                names. If omitted the paths returned by `path` should be node names.\n            then (Optional[str]): The name of a node to execute after the nodes\n                selected by `path`.\n\n        Returns:\n            Self: The instance of the graph, allowing for method chaining.\n\n        Note: Without typehints on the `path` function\'s return value (e.g., `-> Literal[foo, __end__]:`)\n            or a path_map, the graph visualization assumes the edge could transition to any node in the graph.\n\n        '"];
D{"if: self.compiled ?"};
E["logger.warning('Adding an edge to a graph that has already been compiled. This will not be reflected in the compiled graph.')"];
F["path = coerce_to_runnable(path, name=None, trace=True)"];
G["name = path.name or 'condition'"];
H{"if: name in self.branches[source] ?"};
I("raise ValueError(f'Branch with name `{path.name}` already exists for node `{source}`')");
J["self.branches[source][name] = Branch.from_path(path, path_map, then, False)"];
K("return: self");
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| F;
F --> G;
G --> H;
H -->|"T"| I;
H -->|"F"| J;
J --> K;
K --> B;
```

## `Graph.set_entry_point`

```mermaid
flowchart TD;
A("Begin: Graph.set_entry_point");
B("End: Graph.set_entry_point");
C["'Specifies the first node to be called in the graph.\n\n        Equivalent to calling `add_edge(START, key)`.\n\n        Parameters:\n            key (str): The key of the node to set as the entry point.\n\n        Returns:\n            Self: The instance of the graph, allowing for method chaining.\n        '"];
D("return: self.add_edge(START, key)");
A --> C;
C --> D;
D --> B;
```

## `Graph.set_conditional_entry_point`

```mermaid
flowchart TD;
A("Begin: Graph.set_conditional_entry_point");
B("End: Graph.set_conditional_entry_point");
C["'Sets a conditional entry point in the graph.\n\n        Args:\n            path (Union[Callable, Runnable]): The callable that determines the next\n                node or nodes. If not specifying `path_map` it should return one or\n                more nodes. If it returns END, the graph will stop execution.\n            path_map (Optional[dict[str, str]]): Optional mapping of paths to node\n                names. If omitted the paths returned by `path` should be node names.\n            then (Optional[str]): The name of a node to execute after the nodes\n                selected by `path`.\n\n        Returns:\n            Self: The instance of the graph, allowing for method chaining.\n        '"];
D("return: self.add_conditional_edges(START, path, path_map, then)");
A --> C;
C --> D;
D --> B;
```

## `Graph.set_finish_point`

```mermaid
flowchart TD;
A("Begin: Graph.set_finish_point");
B("End: Graph.set_finish_point");
C["'Marks a node as a finish point of the graph.\n\n        If the graph reaches this node, it will cease execution.\n\n        Parameters:\n            key (str): The key of the node to set as the finish point.\n\n        Returns:\n            Self: The instance of the graph, allowing for method chaining.\n        '"];
D("return: self.add_edge(key, END)");
A --> C;
C --> D;
D --> B;
```

## `Graph.validate`

```mermaid
flowchart TD;
A("Begin: Graph.validate");
B("End: Graph.validate");
C["all_sources = {src for src, _ in self._all_edges}"];
AA{"if: START not in all_sources ?"};
AB("raise ValueError('Graph must have an entrypoint: add at least one edge from START to another node')");
AC["all_targets = {end for _, end in self._all_edges}"];
BC{"if: interrupt ?"};
BH["self.compiled = True"];
BI("return: self");
subgraph "Begin: for (start, branches) in self.branches.items()"
D[/"Begin: for (start, branches) in self.branches.items()"\];
E[\"End: for (start, branches) in self.branches.items()"/];
F["all_sources.add(start)"];
subgraph "Begin: for (cond, branch) in branches.items()"
G[/"Begin: for (cond, branch) in branches.items()"\];
H[\"End: for (cond, branch) in branches.items()"/];
I{"if: branch.then is not None ?"};
J{"if: branch.ends is not None ?"};
subgraph "Begin: for end in branch.ends.values()"
K[/"Begin: for end in branch.ends.values()"\];
L[\"End: for end in branch.ends.values()"/];
M{"if: end != END ?"};
N["all_sources.add(end)"];
end
subgraph "Begin: for node in self.nodes"
O[/"Begin: for node in self.nodes"\];
P[\"End: for node in self.nodes"/];
Q{"if: node != start and node != branch.then ?"};
R["all_sources.add(node)"];
end
end
end
subgraph "Begin: for (name, spec) in self.nodes.items()"
S[/"Begin: for (name, spec) in self.nodes.items()"\];
T[\"End: for (name, spec) in self.nodes.items()"/];
U{"if: spec.ends ?"};
V["all_sources.add(name)"];
end
subgraph "Begin: for source in all_sources"
W[/"Begin: for source in all_sources"\];
X[\"End: for source in all_sources"/];
Y{"if: source not in self.nodes and source != START ?"};
Z("raise ValueError(f"Found edge starting at unknown node '{source}'")");
end
subgraph "Begin: for (start, branches) in self.branches.items()"
AD[/"Begin: for (start, branches) in self.branches.items()"\];
AE[\"End: for (start, branches) in self.branches.items()"/];
subgraph "Begin: for (cond, branch) in branches.items()"
AF[/"Begin: for (cond, branch) in branches.items()"\];
AG[\"End: for (cond, branch) in branches.items()"/];
AH{"if: branch.then is not None ?"};
AI["all_targets.add(branch.then)"];
AJ{"if: branch.ends is not None ?"};
AP["all_targets.add(END)"];
subgraph "Begin: for end in branch.ends.values()"
AK[/"Begin: for end in branch.ends.values()"\];
AL[\"End: for end in branch.ends.values()"/];
AM{"if: end not in self.nodes and end != END ?"};
AN("raise ValueError(f"At '{start}' node, '{cond}' branch found unknown target '{end}'")");
AO["all_targets.add(end)"];
end
subgraph "Begin: for node in self.nodes"
AQ[/"Begin: for node in self.nodes"\];
AR[\"End: for node in self.nodes"/];
AS{"if: node != start and node != branch.then ?"};
AT["all_targets.add(node)"];
end
end
end
subgraph "Begin: for (name, spec) in self.nodes.items()"
AU[/"Begin: for (name, spec) in self.nodes.items()"\];
AV[\"End: for (name, spec) in self.nodes.items()"/];
AW{"if: spec.ends ?"};
AX["all_targets.update(spec.ends)"];
end
subgraph "Begin: for target in all_targets"
AY[/"Begin: for target in all_targets"\];
AZ[\"End: for target in all_targets"/];
BA{"if: target not in self.nodes and target != END ?"};
BB("raise ValueError(f'Found edge ending at unknown node `{target}`')");
end
subgraph "Begin: for node in interrupt"
BD[/"Begin: for node in interrupt"\];
BE[\"End: for node in interrupt"/];
BF{"if: node not in self.nodes ?"};
BG("raise ValueError(f'Interrupt node `{node}` not found')");
end
A --> C;
X --> AA;
AA -->|"T"| AB;
AA -->|"F"| AC;
AZ --> BC;
BE --> BH;
BC -->|"F"| BH;
BH --> BI;
BI --> B;
C --> D;
D --> F;
H --> E;
F --> G;
G --> I;
I -->|"T"| J;
L --> H;
P --> H;
I -->|"F"| H;
J -->|"T"| K;
K --> M;
M -->|"T"| N;
N --> L;
M -->|"F"| L;
J -->|"F"| O;
O --> Q;
Q -->|"T"| R;
R --> P;
Q -->|"F"| P;
E --> S;
S --> U;
U -->|"T"| V;
V --> T;
U -->|"F"| T;
T --> W;
W --> Y;
Y -->|"T"| Z;
Z --> X;
Y -->|"F"| X;
AC --> AD;
AG --> AE;
AD --> AF;
AF --> AH;
AH -->|"T"| AI;
AI --> AJ;
AH -->|"F"| AJ;
AJ -->|"F"| AP;
AL --> AG;
AR --> AG;
AJ -->|"T"| AK;
AK --> AM;
AM -->|"T"| AN;
AM -->|"F"| AO;
AO --> AL;
AP --> AQ;
AQ --> AS;
AS -->|"T"| AT;
AT --> AR;
AS -->|"F"| AR;
AE --> AU;
AU --> AW;
AW -->|"T"| AX;
AX --> AV;
AW -->|"F"| AV;
AV --> AY;
AY --> BA;
BA -->|"T"| BB;
BB --> AZ;
BA -->|"F"| AZ;
BC -->|"T"| BD;
BD --> BF;
BF -->|"T"| BG;
BG --> BE;
BF -->|"F"| BE;
```

## `Graph.compile`

```mermaid
flowchart TD;
A("Begin: Graph.compile");
B("End: Graph.compile");
C["interrupt_before = interrupt_before or []"];
D["interrupt_after = interrupt_after or []"];
E["self.validate(interrupt=(interrupt_before if interrupt_before != '*' else []) + interrupt_after if interrupt_after != '*' else [])"];
F["compiled = CompiledGraph(builder=self, nodes={}, channels={START: EphemeralValue(Any), END: EphemeralValue(Any)}, input_channels=START, output_channels=END, stream_mode='values', stream_channels=[], checkpointer=checkpointer, interrupt_before_nodes=interrupt_before, interrupt_after_nodes=interrupt_after, auto_validate=False, debug=debug, name=name or 'LangGraph')"];
R("return: compiled.validate()");
subgraph "Begin: for (key, node) in self.nodes.items()"
G[/"Begin: for (key, node) in self.nodes.items()"\];
H[\"End: for (key, node) in self.nodes.items()"/];
I["compiled.attach_node(key, node)"];
end
subgraph "Begin: for (start, end) in self.edges"
J[/"Begin: for (start, end) in self.edges"\];
K[\"End: for (start, end) in self.edges"/];
L["compiled.attach_edge(start, end)"];
end
subgraph "Begin: for (start, branches) in self.branches.items()"
M[/"Begin: for (start, branches) in self.branches.items()"\];
N[\"End: for (start, branches) in self.branches.items()"/];
subgraph "Begin: for (name, branch) in branches.items()"
O[/"Begin: for (name, branch) in branches.items()"\];
P[\"End: for (name, branch) in branches.items()"/];
Q["compiled.attach_branch(start, name, branch)"];
end
end
A --> C;
C --> D;
D --> E;
E --> F;
N --> R;
R --> B;
F --> G;
G --> I;
I --> H;
H --> J;
J --> L;
L --> K;
K --> M;
P --> N;
M --> O;
O --> Q;
Q --> P;
```

## `CompiledGraph.__init__`

```mermaid
flowchart TD;
A("Begin: CompiledGraph.__init__");
B("End: CompiledGraph.__init__");
C["super().__init__(**kwargs)"];
D["self.builder = builder"];
A --> C;
C --> D;
D --> B;
```

## `CompiledGraph.attach_node`

```mermaid
flowchart TD;
A("Begin: CompiledGraph.attach_node");
B("End: CompiledGraph.attach_node");
C["self.channels[key] = EphemeralValue(Any)"];
D["self.nodes[key] = PregelNode(channels=[], triggers=[], metadata=node.metadata) | node.runnable | ChannelWrite([ChannelWriteEntry(key)], tags=[TAG_HIDDEN])"];
E["cast(list[str], self.stream_channels).append(key)"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `CompiledGraph.attach_edge`

```mermaid
flowchart TD;
A("Begin: CompiledGraph.attach_edge");
B("End: CompiledGraph.attach_edge");
C{"if: end == END ?"};
D["self.nodes[start].writers.append(ChannelWrite([ChannelWriteEntry(END)], tags=[TAG_HIDDEN]))"];
E["self.nodes[end].triggers.append(start)"];
F["cast(list[str], self.nodes[end].channels).append(start)"];
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> F;
D --> B;
F --> B;
```

## `CompiledGraph.attach_branch`

```mermaid
flowchart TD;
A("Begin: CompiledGraph.attach_branch");
B("End: CompiledGraph.attach_branch");
C["writes = [ChannelWriteEntry(f'branch:{start}:{name}:{p}' if p != END else END) if not isinstance(p, Send) else p for p in packets]"];
D("return: ChannelWrite(cast(Sequence[Union[ChannelWriteEntry, Send]], writes), tags=[TAG_HIDDEN])");
E{"if: start == START and start not in self.nodes ?"};
F["self.nodes[start] = Channel.subscribe_to(START, tags=[TAG_HIDDEN])"];
G["self.nodes[start] |= branch.run(branch_writer)"];
H["ends = branch.ends.values() if branch.ends else [node for node in self.nodes]"];
subgraph "Begin: for end in ends"
I[/"Begin: for end in ends"\];
J[\"End: for end in ends"/];
K{"if: end != END ?"};
L["channel_name = f'branch:{start}:{name}:{end}'"];
M["self.channels[channel_name] = EphemeralValue(Any)"];
N["self.nodes[end].triggers.append(channel_name)"];
O["cast(list[str], self.nodes[end].channels).append(channel_name)"];
end
A --> C;
C --> D;
E -->|"T"| F;
F --> G;
E -->|"F"| G;
G --> H;
J --> B;
H --> I;
I --> K;
K -->|"T"| L;
L --> M;
M --> N;
N --> O;
O --> J;
K -->|"F"| J;
```

## `CompiledGraph.attach_branch.branch_writer`

```mermaid
flowchart TD;
A("Begin: CompiledGraph.attach_branch.branch_writer");
B("End: CompiledGraph.attach_branch.branch_writer");
C["writes = [ChannelWriteEntry(f'branch:{start}:{name}:{p}' if p != END else END) if not isinstance(p, Send) else p for p in packets]"];
D("return: ChannelWrite(cast(Sequence[Union[ChannelWriteEntry, Send]], writes), tags=[TAG_HIDDEN])");
A --> C;
C --> D;
D --> B;
```

## `CompiledGraph.get_graph`

```mermaid
flowchart TD;
A("Begin: CompiledGraph.get_graph");
B("End: CompiledGraph.get_graph");
C["'Returns a drawable representation of the computation graph.'"];
D{"if: xray ?"};
E["subgraphs = {k: v.get_graph(config, xray=xray if isinstance(xray, bool) or xray <= 0 else xray - 1) for k, v in self.get_subgraphs() if isinstance(v, (CompiledGraph, RemoteGraph))}"];
F["subgraphs = {}"];
G("return: self._draw_graph(config, subgraphs=subgraphs)");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
E --> G;
F --> G;
G --> B;
```

## `CompiledGraph._draw_graph`

```mermaid
flowchart TD;
A("Begin: CompiledGraph._draw_graph");
B("End: CompiledGraph._draw_graph");
C["graph = DrawableGraph()"];
D["start_nodes: dict[str, DrawableNode] = {START: graph.add_node(self.get_input_schema(config), START)}"];
E["end_nodes: dict[str, DrawableNode] = {}"];
F{"if: end == END and END not in end_nodes ?"};
G["end_nodes[END] = graph.add_node(self.get_output_schema(config), END)"];
H("return: graph.add_edge(start_nodes[start], end_nodes[end], str(label) if label is not None else None, conditional)");
BM("return: graph");
subgraph "Begin: for (key, n) in self.builder.nodes.items()"
I[/"Begin: for (key, n) in self.builder.nodes.items()"\];
J[\"End: for (key, n) in self.builder.nodes.items()"/];
K["node = n.runnable"];
L["metadata = n.metadata or {}"];
M{"if: key in self.interrupt_before_nodes and key in self.interrupt_after_nodes ?"};
N["metadata['__interrupt'] = 'before,after'"];
O{"if: key in self.interrupt_before_nodes ?"};
P["metadata['__interrupt'] = 'before'"];
Q{"if: key in self.interrupt_after_nodes ?"};
R["metadata['__interrupt'] = 'after'"];
S{"if: key in subgraphs ?"};
T["subgraph = subgraphs[key]"];
U["subgraph.trim_first_node()"];
V["subgraph.trim_last_node()"];
W{"if: len(subgraph.nodes) >= 1 ?"};
X["(e, s) = graph.extend(subgraph, prefix=key)"];
Y{"if: e is None ?"};
Z["logger.warning(fCould not extend subgraph '{key}' due to missing entrypoint)"];
AA["continue"];
AB{"if: s is not None ?"};
AC["start_nodes[key] = s"];
AD["end_nodes[key] = e"];
AE["nn = graph.add_node(node, key, metadata=metadata or None)"];
AF["start_nodes[key] = nn"];
AG["end_nodes[key] = nn"];
AH["nn = graph.add_node(node, key, metadata=metadata or None)"];
AI["start_nodes[key] = nn"];
AJ["end_nodes[key] = nn"];
end
subgraph "Begin: for (start, end) in sorted(self.builder._all_edges)"
AK[/"Begin: for (start, end) in sorted(self.builder._all_edges)"\];
AL[\"End: for (start, end) in sorted(self.builder._all_edges)"/];
AM["add_edge(start, end)"];
end
subgraph "Begin: for (start, branches) in self.builder.branches.items()"
AN[/"Begin: for (start, branches) in self.builder.branches.items()"\];
AO[\"End: for (start, branches) in self.builder.branches.items()"/];
AP["default_ends = {**{k: k for k in self.builder.nodes if k != start}, END: END}"];
subgraph "Begin: for (_, branch) in branches.items()"
AQ[/"Begin: for (_, branch) in branches.items()"\];
AR[\"End: for (_, branch) in branches.items()"/];
AS{"if: branch.ends is not None ?"};
AT["ends = branch.ends"];
AU{"if: branch.then is not None ?"};
AV["ends = {k: k for k in default_ends if k not in (END, branch.then)}"];
AW["ends = cast(dict[Hashable, str], default_ends)"];
subgraph "Begin: for (label, end) in ends.items()"
AX[/"Begin: for (label, end) in ends.items()"\];
AY[\"End: for (label, end) in ends.items()"/];
AZ["add_edge(start, end, label if label != end else None, conditional=True)"];
BA{"if: branch.then is not None ?"};
BB["add_edge(end, branch.then)"];
end
end
end
subgraph "Begin: for (key, n) in self.builder.nodes.items()"
BC[/"Begin: for (key, n) in self.builder.nodes.items()"\];
BD[\"End: for (key, n) in self.builder.nodes.items()"/];
BE{"if: isinstance(n.ends, dict) ?"};
BI{"if: isinstance(n.ends, tuple) ?"};
subgraph "Begin: for (end, label) in n.ends.items()"
BF[/"Begin: for (end, label) in n.ends.items()"\];
BG[\"End: for (end, label) in n.ends.items()"/];
BH["add_edge(key, end, label, conditional=True)"];
end
subgraph "Begin: for end in n.ends"
BJ[/"Begin: for end in n.ends"\];
BK[\"End: for end in n.ends"/];
BL["add_edge(key, end, conditional=True)"];
end
end
A --> C;
C --> D;
D --> E;
E --> F;
F -->|"T"| G;
G --> H;
F -->|"F"| H;
BD --> BM;
BM --> B;
I --> K;
K --> L;
L --> M;
M -->|"T"| N;
M -->|"F"| O;
O -->|"T"| P;
O -->|"F"| Q;
Q -->|"T"| R;
N --> S;
P --> S;
R --> S;
Q -->|"F"| S;
S -->|"T"| T;
T --> U;
U --> V;
V --> W;
W -->|"T"| X;
X --> Y;
Y -->|"T"| Z;
Z --> AA;
AA --> I;
Y -->|"F"| AB;
AB -->|"T"| AC;
AC --> AD;
AB -->|"F"| AD;
W -->|"F"| AE;
AE --> AF;
AF --> AG;
S -->|"F"| AH;
AH --> AI;
AI --> AJ;
AD --> J;
AG --> J;
AJ --> J;
J --> AK;
AK --> AM;
AM --> AL;
AL --> AN;
AN --> AP;
AR --> AO;
AP --> AQ;
AQ --> AS;
AS -->|"T"| AT;
AS -->|"F"| AU;
AU -->|"T"| AV;
AU -->|"F"| AW;
AY --> AR;
AT --> AX;
AV --> AX;
AW --> AX;
AX --> AZ;
AZ --> BA;
BA -->|"T"| BB;
BB --> AY;
BA -->|"F"| AY;
AO --> BC;
BC --> BE;
BE -->|"F"| BI;
BG --> BD;
BK --> BD;
BI -->|"F"| BD;
BE -->|"T"| BF;
BF --> BH;
BH --> BG;
BI -->|"T"| BJ;
BJ --> BL;
BL --> BK;
```

## `CompiledGraph._draw_graph.add_edge`

```mermaid
flowchart TD;
A("Begin: CompiledGraph._draw_graph.add_edge");
B("End: CompiledGraph._draw_graph.add_edge");
C{"if: end == END and END not in end_nodes ?"};
D["end_nodes[END] = graph.add_node(self.get_output_schema(config), END)"];
E("return: graph.add_edge(start_nodes[start], end_nodes[end], str(label) if label is not None else None, conditional)");
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E --> B;
```

## `CompiledGraph._repr_mimebundle_`

```mermaid
flowchart TD;
A("Begin: CompiledGraph._repr_mimebundle_");
B("End: CompiledGraph._repr_mimebundle_");
C["'Mime bundle used by Jupyter to display the graph'"];
D("return: {'text/plain': repr(self), 'image/png': self.get_graph().draw_mermaid_png()}");
A --> C;
C --> D;
D --> B;
```

## `_warn_invalid_state_schema`

```mermaid
flowchart TD;
A("Begin: _warn_invalid_state_schema");
B("End: _warn_invalid_state_schema");
C{"if: isinstance(schema, type) ?"};
D("return: ");
E{"if: typing.get_args(schema) ?"};
F("return: ");
G["warnings.warn(f'Invalid state_schema: {schema}. Expected a type or Annotated[type, reducer]. Please provide a valid schema to ensure correct updates.\n See: https://langchain-ai.github.io/langgraph/reference/graphs/#stategraph')"];
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
G --> B;
```

## `_get_node_name`

```mermaid
flowchart TD;
A("Begin: _get_node_name");
B("End: _get_node_name");
C{"if: isinstance(node, Runnable) ?"};
D("return: node.get_name()");
E{"if: callable(node) ?"};
F("return: getattr(node, '__name__', node.__class__.__name__)");
G("raise TypeError(f'Unsupported node type: {type(node)}')");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
D --> B;
F --> B;
G --> B;
```

## `StateGraph.__init__`

```mermaid
flowchart TD;
A("Begin: StateGraph.__init__");
B("End: StateGraph.__init__");
C["super().__init__()"];
D{"if: state_schema is None ?"};
E{"if: input is None or output is None ?"};
F("raise ValueError('Must provide state_schema or input and output')");
G["state_schema = input"];
H["warnings.warn('Initializing StateGraph without state_schema is deprecated. Please pass in an explicit state_schema instead of just an input and output schema.', LangGraphDeprecationWarning, stacklevel=2)"];
I{"if: input is None ?"};
J["input = state_schema"];
K{"if: output is None ?"};
L["output = state_schema"];
M["self.schemas = {}"];
N["self.channels = {}"];
O["self.managed = {}"];
P["self.type_hints: dict[Type[Any], dict[str, Any]] = {}"];
Q["self.schema = state_schema"];
R["self.input = input"];
S["self.output = output"];
T["self._add_schema(state_schema)"];
U["self._add_schema(input, allow_managed=False)"];
V["self._add_schema(output, allow_managed=False)"];
W["self.config_schema = config_schema"];
X["self.waiting_edges: set[tuple[tuple[str, ...], str]] = set()"];
A --> C;
C --> D;
D -->|"T"| E;
E -->|"T"| F;
E -->|"F"| G;
G --> H;
D -->|"F"| I;
I -->|"T"| J;
J --> K;
I -->|"F"| K;
K -->|"T"| L;
H --> M;
L --> M;
K -->|"F"| M;
M --> N;
N --> O;
O --> P;
P --> Q;
Q --> R;
R --> S;
S --> T;
T --> U;
U --> V;
V --> W;
W --> X;
X --> B;
```

## `StateGraph._all_edges`

```mermaid
flowchart TD;
A("Begin: StateGraph._all_edges");
B("End: StateGraph._all_edges");
C("return: self.edges | {(start, end) for starts, end in self.waiting_edges for start in starts}");
A --> C;
C --> B;
```

## `StateGraph._add_schema`

```mermaid
flowchart TD;
A("Begin: StateGraph._add_schema");
B("End: StateGraph._add_schema");
C{"if: schema not in self.schemas ?"};
D["_warn_invalid_state_schema(schema)"];
E["(channels, managed, type_hints) = _get_channels(schema)"];
F{"if: managed and not allow_managed ?"};
G["names = ', '.join(managed)"];
H["schema_name = getattr(schema, '__name__', '')"];
I("raise ValueError(f'Invalid managed channels detected in {schema_name}: {names}. Managed channels are not permitted in Input/Output schema.')");
J["self.schemas[schema] = {**channels, **managed}"];
K["self.type_hints[schema] = type_hints"];
subgraph "Begin: for (key, channel) in channels.items()"
L[/"Begin: for (key, channel) in channels.items()"\];
M[\"End: for (key, channel) in channels.items()"/];
N{"if: key in self.channels ?"};
O{"if: self.channels[key] != channel ?"};
P{"if: isinstance(channel, LastValue) ?"};
Q("raise ValueError(f"Channel '{key}' already exists with a different type")");
R["self.channels[key] = channel"];
end
subgraph "Begin: for (key, managed) in managed.items()"
S[/"Begin: for (key, managed) in managed.items()"\];
T[\"End: for (key, managed) in managed.items()"/];
U{"if: key in self.managed ?"};
V{"if: self.managed[key] != managed ?"};
W("raise ValueError(f"Managed value '{key}' already exists with a different type")");
X["self.managed[key] = managed"];
end
A --> C;
C -->|"T"| D;
D --> E;
E --> F;
F -->|"T"| G;
G --> H;
H --> I;
F -->|"F"| J;
J --> K;
T --> B;
C -->|"F"| B;
K --> L;
L --> N;
N -->|"T"| O;
O -->|"T"| P;
P -->|"F"| Q;
N -->|"F"| R;
P -->|"T"| M;
Q --> M;
O -->|"F"| M;
R --> M;
M --> S;
S --> U;
U -->|"T"| V;
V -->|"T"| W;
U -->|"F"| X;
W --> T;
V -->|"F"| T;
X --> T;
```

## `StateGraph.add_node`

```mermaid
flowchart TD;
A("Begin: StateGraph.add_node");
B("End: StateGraph.add_node");
C["'Adds a new node to the state graph.\n        Will take the name of the function/runnable as the node name.\n\n        Args:\n            node (RunnableLike): The function or runnable this node will run.\n\n        Raises:\n            ValueError: If the key is already being used as a state key.\n\n        Returns:\n            Self: The instance of the state graph, allowing for method chaining.\n        '"];
D["..."];
A --> C;
C --> D;
D --> B;
```

## `StateGraph.add_node`

```mermaid
flowchart TD;
A("Begin: StateGraph.add_node");
B("End: StateGraph.add_node");
C["'Adds a new node to the state graph.\n\n        Args:\n            node (str): The key of the node.\n            action (RunnableLike): The action associated with the node.\n\n        Raises:\n            ValueError: If the key is already being used as a state key.\n\n        Returns:\n            Self: The instance of the state graph, allowing for method chaining.\n        '"];
D["..."];
A --> C;
C --> D;
D --> B;
```

## `StateGraph.add_node`

```mermaid
flowchart TD;
A("Begin: StateGraph.add_node");
B("End: StateGraph.add_node");
C["'Adds a new node to the state graph.\n\n        Will take the name of the function/runnable as the node name.\n\n        Args:\n            node (Union[str, RunnableLike]): The function or runnable this node will run.\n            action (Optional[RunnableLike]): The action associated with the node. (default: None)\n            metadata (Optional[dict[str, Any]]): The metadata associated with the node. (default: None)\n            input (Optional[Type[Any]]): The input schema for the node. (default: the graph\'s input schema)\n            retry (Optional[RetryPolicy]): The policy for retrying the node. (default: None)\n            destinations (Optional[Union[dict[str, str], tuple[str]]]): Destinations that indicate where a node can route to.\n                This is useful for edgeless graphs with nodes that return `Command` objects.\n                If a dict is provided, the keys will be used as the target node names and the values will be used as the labels for the edges.\n                If a tuple is provided, the values will be used as the target node names.\n                NOTE: this is only used for graph rendering and doesn\'t have any effect on the graph execution.\n        Raises:\n            ValueError: If the key is already being used as a state key.\n\n        Examples:\n            ```pycon\n            >>> from langgraph.graph import START, StateGraph\n            ...\n            >>> def my_node(state, config):\n            ...    return {x: state[x] + 1}\n            ...\n            >>> builder = StateGraph(dict)\n            >>> builder.add_node(my_node)  # node name will be \'my_node\'\n            >>> builder.add_edge(START, my_node)\n            >>> graph = builder.compile()\n            >>> graph.invoke({x: 1})\n            {\'x\': 2}\n            ```\n            Customize the name:\n\n            ```pycon\n            >>> builder = StateGraph(dict)\n            >>> builder.add_node(my_fair_node, my_node)\n            >>> builder.add_edge(START, my_fair_node)\n            >>> graph = builder.compile()\n            >>> graph.invoke({x: 1})\n            {\'x\': 2}\n            ```\n\n        Returns:\n            Self: The instance of the state graph, allowing for method chaining.\n        '"];
D{"if: not isinstance(node, str) ?"};
E["action = node"];
F{"if: isinstance(action, Runnable) ?"};
G["node = action.get_name()"];
H["node = getattr(action, '__name__', action.__class__.__name__)"];
I{"if: node is None ?"};
J("raise ValueError('Node name must be provided if action is not a function')");
K{"if: node in self.channels ?"};
L("raise ValueError(f"'{node}' is already being used as a state key")");
M{"if: self.compiled ?"};
N["logger.warning('Adding a node to a graph that has already been compiled. This will not be reflected in the compiled graph.')"];
O{"if: not isinstance(node, str) ?"};
P["action = node"];
Q["node = cast(str, getattr(action, 'name', getattr(action, '__name__', None)))"];
R{"if: node is None ?"};
S("raise ValueError('Node name must be provided if action is not a function')");
T{"if: action is None ?"};
U("raise RuntimeError");
V{"if: node in self.nodes ?"};
W("raise ValueError(f'Node `{node}` already present.')");
X{"if: node == END or node == START ?"};
Y("raise ValueError(f'Node `{node}` is reserved.')");
AD["ends: Union[tuple[str, ...], dict[str, str]] = EMPTY_SEQ"];
AZ{"except (NameError, TypeError, StopIteration) ?"};
BA{"if: destinations is not None ?"};
BB["ends = destinations"];
BC{"if: input is not None ?"};
BD["self._add_schema(input)"];
BE["self.nodes[cast(str, node)] = StateNodeSpec(coerce_to_runnable(action, name=cast(str, node), trace=False), metadata, input=input or self.schema, retry_policy=retry, ends=ends)"];
BF("return: self");
subgraph "Begin: for character in (NS_SEP, NS_END)"
Z[/"Begin: for character in (NS_SEP, NS_END)"\];
AA[\"End: for character in (NS_SEP, NS_END)"/];
AB{"if: character in cast(str, node) ?"};
AC("raise ValueError(f"'{character}' is a reserved character and is not allowed in the node names.")");
end
subgraph "Begin: try"
AE[/"Begin: try"\];
AF[\"End: try"/];
AG{"if: (isfunction(action) or ismethod(action) or ismethod(getattr(action, '__call__', None))) and (hints := (get_type_hints(getattr(action, '__call__')) or get_type_hints(action))) ?"};
AH{"if: input is None ?"};
AI["first_parameter_name = next(iter(inspect.signature(cast(FunctionType, action)).parameters.keys()))"];
AJ{"if: (input_hint := hints.get(first_parameter_name)) ?"};
AK{"if: isinstance(input_hint, type) and get_type_hints(input_hint) ?"};
AL["input = input_hint"];
AM{"if: (rtn := hints.get('return')) ?"};
AN["rtn_origin = get_origin(rtn)"];
AO{"if: rtn_origin is Union ?"};
AP["rtn_args = get_args(rtn)"];
AX{"if: rtn_origin is Command and (rargs := get_args(rtn)) and get_origin(rargs[0]) is Literal and (vals := get_args(rargs[0])) ?"};
AY["ends = vals"];
subgraph "Begin: for arg in rtn_args"
AQ[/"Begin: for arg in rtn_args"\];
AR[\"End: for arg in rtn_args"/];
AS["arg_origin = get_origin(arg)"];
AT{"if: arg_origin is Command ?"};
AU["rtn = arg"];
AV["rtn_origin = arg_origin"];
AW["break"];
end
end
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
F -->|"T"| G;
F -->|"F"| H;
G --> I;
H --> I;
I -->|"T"| J;
I -->|"F"| K;
D -->|"F"| K;
K -->|"T"| L;
K -->|"F"| M;
M -->|"T"| N;
N --> O;
M -->|"F"| O;
O -->|"T"| P;
P --> Q;
Q --> R;
R -->|"T"| S;
R -->|"F"| T;
O -->|"F"| T;
T -->|"T"| U;
T -->|"F"| V;
V -->|"T"| W;
V -->|"F"| X;
X -->|"T"| Y;
AA --> AD;
AF --> AZ;
AZ -->|"T"| BA;
AZ -->|"F"| BA;
BA -->|"T"| BB;
BB --> BC;
BA -->|"F"| BC;
BC -->|"T"| BD;
BD --> BE;
BC -->|"F"| BE;
BE --> BF;
BF --> B;
X -->|"F"| Z;
Z --> AB;
AB -->|"T"| AC;
AC --> AA;
AB -->|"F"| AA;
AD --> AE;
AE --> AG;
AG -->|"T"| AH;
AH -->|"T"| AI;
AI --> AJ;
AJ -->|"T"| AK;
AK -->|"T"| AL;
AL --> AM;
AK -->|"F"| AM;
AJ -->|"F"| AM;
AH -->|"F"| AM;
AM -->|"T"| AN;
AN --> AO;
AO -->|"T"| AP;
AR --> AX;
AO -->|"F"| AX;
AX -->|"T"| AY;
AY --> AF;
AX -->|"F"| AF;
AM -->|"F"| AF;
AG -->|"F"| AF;
AP --> AQ;
AQ --> AS;
AS --> AT;
AT -->|"T"| AU;
AU --> AV;
AV --> AW;
AW --> AR;
AT -->|"F"| AR;
```

## `StateGraph.add_edge`

```mermaid
flowchart TD;
A("Begin: StateGraph.add_edge");
B("End: StateGraph.add_edge");
C["Adds a directed edge from the start node (or list of start nodes) to the end node.\n\n        When a single start node is provided, the graph will wait for that node to complete\n        before executing the end node. When multiple start nodes are provided,\n        the graph will wait for ALL of the start nodes to complete before executing the end node.\n\n        Args:\n            start_key (Union[str, list[str]]): The key(s) of the start node(s) of the edge.\n            end_key (str): The key of the end node of the edge.\n\n        Raises:\n            ValueError: If the start key is 'END' or if the start key or end key is not present in the graph.\n\n        Returns:\n            Self: The instance of the state graph, allowing for method chaining.\n        "];
D{"if: isinstance(start_key, str) ?"};
E("return: super().add_edge(start_key, end_key)");
F{"if: self.compiled ?"};
G["logger.warning('Adding an edge to a graph that has already been compiled. This will not be reflected in the compiled graph.')"];
N{"if: end_key == START ?"};
O("raise ValueError('START cannot be an end node')");
P{"if: end_key != END and end_key not in self.nodes ?"};
Q("raise ValueError(f'Need to add_node `{end_key}` first')");
R["self.waiting_edges.add((tuple(start_key), end_key))"];
S("return: self");
subgraph "Begin: for start in start_key"
H[/"Begin: for start in start_key"\];
I[\"End: for start in start_key"/];
J{"if: start == END ?"};
K("raise ValueError('END cannot be a start node')");
L{"if: start not in self.nodes ?"};
M("raise ValueError(f'Need to add_node `{start}` first')");
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
I --> N;
N -->|"T"| O;
N -->|"F"| P;
P -->|"T"| Q;
P -->|"F"| R;
R --> S;
S --> B;
G --> H;
F -->|"F"| H;
H --> J;
J -->|"T"| K;
J -->|"F"| L;
L -->|"T"| M;
M --> I;
L -->|"F"| I;
```

## `StateGraph.add_conditional_edges`

```mermaid
flowchart TD;
A("Begin: StateGraph.add_conditional_edges");
B("End: StateGraph.add_conditional_edges");
C["'Add a conditional edge from the starting node to any number of destination nodes.\n\n        Args:\n            source (str): The starting node. This conditional edge will run when\n                exiting this node.\n            path (Union[Callable, Runnable]): The callable that determines the next\n                node or nodes. If not specifying `path_map` it should return one or\n                more nodes. If it returns END, the graph will stop execution.\n            path_map (Optional[dict[Hashable, str]]): Optional mapping of paths to node\n                names. If omitted the paths returned by `path` should be node names.\n            then (Optional[str]): The name of a node to execute after the nodes\n                selected by `path`.\n\n        Returns:\n            Self: The instance of the graph, allowing for method chaining.\n\n        Note: Without typehints on the `path` function\'s return value (e.g., `-> Literal[foo, __end__]:`)\n            or a path_map, the graph visualization assumes the edge could transition to any node in the graph.\n\n        '"];
D{"if: self.compiled ?"};
E["logger.warning('Adding an edge to a graph that has already been compiled. This will not be reflected in the compiled graph.')"];
F["path = coerce_to_runnable(path, name=None, trace=True)"];
G["name = path.name or 'condition'"];
H{"if: name in self.branches[source] ?"};
I("raise ValueError(f'Branch with name `{path.name}` already exists for node `{source}`')");
J["self.branches[source][name] = Branch.from_path(path, path_map, then, True)"];
K{"if: (schema := self.branches[source][name].input_schema) ?"};
L["self._add_schema(schema)"];
M("return: self");
A --> C;
C --> D;
D -->|"T"| E;
E --> F;
D -->|"F"| F;
F --> G;
G --> H;
H -->|"T"| I;
H -->|"F"| J;
J --> K;
K -->|"T"| L;
L --> M;
K -->|"F"| M;
M --> B;
```

## `StateGraph.add_sequence`

```mermaid
flowchart TD;
A("Begin: StateGraph.add_sequence");
B("End: StateGraph.add_sequence");
C["'Add a sequence of nodes that will be executed in the provided order.\n\n        Args:\n            nodes: A sequence of RunnableLike objects (e.g. a LangChain Runnable or a callable) or (name, RunnableLike) tuples.\n                If no names are provided, the name will be inferred from the node object (e.g. a runnable or a callable name).\n                Each node will be executed in the order provided.\n\n        Raises:\n            ValueError: if the sequence is empty.\n            ValueError: if the sequence contains duplicate node names.\n\n        Returns:\n            Self: The instance of the state graph, allowing for method chaining.\n        '"];
D{"if: len(nodes) < 1 ?"};
E("raise ValueError('Sequence requires at least one node.')");
F["previous_name: Optional[str] = None"];
R("return: self");
subgraph "Begin: for node in nodes"
G[/"Begin: for node in nodes"\];
H[\"End: for node in nodes"/];
I{"if: isinstance(node, tuple) and len(node) == 2 ?"};
J["(name, node) = node"];
K["name = _get_node_name(node)"];
L{"if: name in self.nodes ?"};
M("raise ValueError(f"Node names must be unique: node with the name '{name}' already exists. If you need to use two different runnables/callables with the same name (for example, using `lambda`), please provide them as tuples (name, runnable/callable).")");
N["self.add_node(name, node)"];
O{"if: previous_name is not None ?"};
P["self.add_edge(previous_name, name)"];
Q["previous_name = name"];
end
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
H --> R;
R --> B;
F --> G;
G --> I;
I -->|"T"| J;
I -->|"F"| K;
J --> L;
K --> L;
L -->|"T"| M;
L -->|"F"| N;
N --> O;
O -->|"T"| P;
P --> Q;
O -->|"F"| Q;
Q --> H;
```

## `StateGraph.compile`

```mermaid
flowchart TD;
A("Begin: StateGraph.compile");
B("End: StateGraph.compile");
C["'Compiles the state graph into a `CompiledGraph` object.\n\n        The compiled graph implements the `Runnable` interface and can be invoked,\n        streamed, batched, and run asynchronously.\n\n        Args:\n            checkpointer (Optional[Union[Checkpointer, Literal[False]]]): A checkpoint saver object or flag.\n                If provided, this Checkpointer serves as a fully versioned short-term memory for the graph,\n                allowing it to be paused, resumed, and replayed from any point.\n                If None, it may inherit the parent graph\'s checkpointer when used as a subgraph.\n                If False, it will not use or inherit any checkpointer.\n            interrupt_before (Optional[Sequence[str]]): An optional list of node names to interrupt before.\n            interrupt_after (Optional[Sequence[str]]): An optional list of node names to interrupt after.\n            debug (bool): A flag indicating whether to enable debug mode.\n\n        Returns:\n            CompiledStateGraph: The compiled state graph.\n        '"];
D["interrupt_before = interrupt_before or []"];
E["interrupt_after = interrupt_after or []"];
F["self.validate(interrupt=(interrupt_before if interrupt_before != '*' else []) + interrupt_after if interrupt_after != '*' else [])"];
G["output_channels = '__root__' if len(self.schemas[self.output]) == 1 and '__root__' in self.schemas[self.output] else [key for key, val in self.schemas[self.output].items() if not is_managed_value(val)]"];
H["stream_channels = '__root__' if len(self.channels) == 1 and '__root__' in self.channels else [key for key, val in self.channels.items() if not is_managed_value(val)]"];
I["compiled = CompiledStateGraph(builder=self, config_type=self.config_schema, input_model=self.input if len(self.channels) > 1 and isclass(self.input) and issubclass(self.input, (BaseModel, BaseModelV1)) else None, nodes={}, channels={**self.channels, **self.managed, START: EphemeralValue(self.input)}, input_channels=START, stream_mode='updates', output_channels=output_channels, stream_channels=stream_channels, checkpointer=checkpointer, interrupt_before_nodes=interrupt_before, interrupt_after_nodes=interrupt_after, auto_validate=False, debug=debug, store=store, name=name or 'LangGraph')"];
J["compiled.attach_node(START, None)"];
N["compiled.attach_branch(START, SELF, CONTROL_BRANCH, with_reader=False)"];
AC("return: compiled.validate()");
subgraph "Begin: for (key, node) in self.nodes.items()"
K[/"Begin: for (key, node) in self.nodes.items()"\];
L[\"End: for (key, node) in self.nodes.items()"/];
M["compiled.attach_node(key, node)"];
end
subgraph "Begin: for (key, node) in self.nodes.items()"
O[/"Begin: for (key, node) in self.nodes.items()"\];
P[\"End: for (key, node) in self.nodes.items()"/];
Q["compiled.attach_branch(key, SELF, CONTROL_BRANCH, with_reader=False)"];
end
subgraph "Begin: for (start, end) in self.edges"
R[/"Begin: for (start, end) in self.edges"\];
S[\"End: for (start, end) in self.edges"/];
T["compiled.attach_edge(start, end)"];
end
subgraph "Begin: for (starts, end) in self.waiting_edges"
U[/"Begin: for (starts, end) in self.waiting_edges"\];
V[\"End: for (starts, end) in self.waiting_edges"/];
W["compiled.attach_edge(starts, end)"];
end
subgraph "Begin: for (start, branches) in self.branches.items()"
X[/"Begin: for (start, branches) in self.branches.items()"\];
Y[\"End: for (start, branches) in self.branches.items()"/];
subgraph "Begin: for (name, branch) in branches.items()"
Z[/"Begin: for (name, branch) in branches.items()"\];
AA[\"End: for (name, branch) in branches.items()"/];
AB["compiled.attach_branch(start, name, branch)"];
end
end
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> H;
H --> I;
I --> J;
L --> N;
Y --> AC;
AC --> B;
J --> K;
K --> M;
M --> L;
N --> O;
O --> Q;
Q --> P;
P --> R;
R --> T;
T --> S;
S --> U;
U --> W;
W --> V;
V --> X;
AA --> Y;
X --> Z;
Z --> AB;
AB --> AA;
```

## `CompiledStateGraph.get_input_schema`

```mermaid
flowchart TD;
A("Begin: CompiledStateGraph.get_input_schema");
B("End: CompiledStateGraph.get_input_schema");
C("return: _get_schema(typ=self.builder.input, schemas=self.builder.schemas, channels=self.builder.channels, name=self.get_name('Input'))");
A --> C;
C --> B;
```

## `CompiledStateGraph.get_output_schema`

```mermaid
flowchart TD;
A("Begin: CompiledStateGraph.get_output_schema");
B("End: CompiledStateGraph.get_output_schema");
C("return: _get_schema(typ=self.builder.output, schemas=self.builder.schemas, channels=self.builder.channels, name=self.get_name('Output'))");
A --> C;
C --> B;
```

## `CompiledStateGraph.attach_node`

```mermaid
flowchart TD;
A("Begin: CompiledStateGraph.attach_node");
B("End: CompiledStateGraph.attach_node");
C{"if: key == START ?"};
D["output_keys = [k for k, v in self.builder.schemas[self.builder.input].items() if not is_managed_value(v)]"];
E["output_keys = list(self.builder.channels) + [k for k, v in self.builder.managed.items() if is_writable_managed_value(v)]"];
F{"if: isinstance(input, Command) ?"};
G{"if: input.graph == Command.PARENT ?"};
H("return: ()");
I("return: input._update_as_tuples()");
J{"if: isinstance(input, (list, tuple)) and input and any(isinstance(i, Command) for i in input) ?"};
K["updates: list[tuple[str, Any]] = []"];
S("return: updates");
T{"if: input is not None ?"};
U("return: [('__root__', input)]");
V{"if: input is None ?"};
W("return: None");
X{"if: isinstance(input, dict) ?"};
Y("return: [(k, v) for k, v in input.items() if k in output_keys]");
Z{"if: isinstance(input, Command) ?"};
AA{"if: input.graph == Command.PARENT ?"};
AB("return: None");
AC("return: [(k, v) for k, v in input._update_as_tuples() if k in output_keys]");
AD{"if: isinstance(input, (list, tuple)) and input and any(isinstance(i, Command) for i in input) ?"};
AE["updates: list[tuple[str, Any]] = []"];
AM("return: updates");
AN{"if: (t := type(input)) and get_type_hints(t) ?"};
AO{"if: isinstance(input, BaseModel) ?"};
AP["keep: Optional[set[str]] = input.model_fields_set"];
AQ["defaults = {k: v.default for k, v in input.model_fields.items()}"];
AR{"if: isinstance(input, BaseModelV1) ?"};
AS["keep = input.__fields_set__"];
AT["defaults = {k: v.default for k, v in t.__fields__.items()}"];
AU["keep = None"];
AV["defaults = {}"];
AW("return: [(k, value) for k in output_keys if (value := getattr(input, k, MISSING)) is not MISSING and (value is not None or defaults.get(k, MISSING) is not None or keep is not None and k in keep)]");
AX["msg = create_error_message(message=f'Expected dict, got {input}', error_code=ErrorCode.INVALID_GRAPH_NODE_RETURN_VALUE)"];
AY("raise InvalidUpdateError(msg)");
AZ["write_entries: list[Union[ChannelWriteEntry, ChannelWriteTupleEntry]] = [ChannelWriteTupleEntry(mapper=_get_root if output_keys == ['__root__'] else _get_updates)]"];
BA{"if: key == START ?"};
BB["self.nodes[key] = PregelNode(tags=[TAG_HIDDEN], triggers=[START], channels=[START], writers=[ChannelWrite(write_entries, tags=[TAG_HIDDEN])])"];
BC{"if: node is not None ?"};
BD["input_schema = node.input if node else self.builder.schema"];
BE["input_values = {k: k for k in self.builder.schemas[input_schema]}"];
BF["is_single_input = len(input_values) == 1 and '__root__' in input_values"];
BG["branch_channel = f'branch:to:{key}'"];
BH["self.channels[key] = EphemeralValue(Any, guard=False)"];
BI["self.channels[branch_channel] = EphemeralValue(Any, guard=False)"];
BJ["self.nodes[key] = PregelNode(triggers=[branch_channel], channels=list(input_values) if is_single_input else input_values, mapper=_pick_mapper(list(input_values), input_schema, self.builder.type_hints[input_schema]), writers=[ChannelWrite(write_entries + [ChannelWriteEntry(key, key)], tags=[TAG_HIDDEN])], metadata=node.metadata, retry_policy=node.retry_policy, bound=node.runnable)"];
BK("raise RuntimeError");
subgraph "Begin: for i in input"
L[/"Begin: for i in input"\];
M[\"End: for i in input"/];
N{"if: isinstance(i, Command) ?"};
O{"if: i.graph == Command.PARENT ?"};
P["continue"];
Q["updates.extend(i._update_as_tuples())"];
R["updates.append(('__root__', i))"];
end
subgraph "Begin: for i in input"
AF[/"Begin: for i in input"\];
AG[\"End: for i in input"/];
AH{"if: isinstance(i, Command) ?"};
AI{"if: i.graph == Command.PARENT ?"};
AJ["continue"];
AK["updates.extend((k, v) for k, v in i._update_as_tuples() if k in output_keys)"];
AL["updates.extend(_get_updates(i) or ())"];
end
A --> C;
C -->|"T"| D;
C -->|"F"| E;
D --> F;
E --> F;
F -->|"T"| G;
G -->|"T"| H;
G -->|"F"| I;
F -->|"F"| J;
J -->|"T"| K;
M --> S;
J -->|"F"| T;
T -->|"T"| U;
T -->|"F"| V;
V -->|"T"| W;
V -->|"F"| X;
X -->|"T"| Y;
X -->|"F"| Z;
Z -->|"T"| AA;
AA -->|"T"| AB;
AA -->|"F"| AC;
Z -->|"F"| AD;
AD -->|"T"| AE;
AG --> AM;
AD -->|"F"| AN;
AN -->|"T"| AO;
AO -->|"T"| AP;
AP --> AQ;
AO -->|"F"| AR;
AR -->|"T"| AS;
AS --> AT;
AR -->|"F"| AU;
AU --> AV;
AQ --> AW;
AT --> AW;
AV --> AW;
AN -->|"F"| AX;
AX --> AY;
AZ --> BA;
BA -->|"T"| BB;
BA -->|"F"| BC;
BC -->|"T"| BD;
BD --> BE;
BE --> BF;
BF --> BG;
BG --> BH;
BH --> BI;
BI --> BJ;
BC -->|"F"| BK;
BB --> B;
BJ --> B;
BK --> B;
K --> L;
L --> N;
N -->|"T"| O;
O -->|"T"| P;
P --> L;
O -->|"F"| Q;
N -->|"F"| R;
Q --> M;
R --> M;
AE --> AF;
AF --> AH;
AH -->|"T"| AI;
AI -->|"T"| AJ;
AJ --> AF;
AI -->|"F"| AK;
AH -->|"F"| AL;
AK --> AG;
AL --> AG;
```

## `CompiledStateGraph.attach_node._get_root`

```mermaid
flowchart TD;
A("Begin: CompiledStateGraph.attach_node._get_root");
B("End: CompiledStateGraph.attach_node._get_root");
C{"if: isinstance(input, Command) ?"};
D{"if: input.graph == Command.PARENT ?"};
E("return: ()");
F("return: input._update_as_tuples()");
G{"if: isinstance(input, (list, tuple)) and input and any(isinstance(i, Command) for i in input) ?"};
H["updates: list[tuple[str, Any]] = []"];
P("return: updates");
Q{"if: input is not None ?"};
R("return: [('__root__', input)]");
subgraph "Begin: for i in input"
I[/"Begin: for i in input"\];
J[\"End: for i in input"/];
K{"if: isinstance(i, Command) ?"};
L{"if: i.graph == Command.PARENT ?"};
M["continue"];
N["updates.extend(i._update_as_tuples())"];
O["updates.append(('__root__', i))"];
end
A --> C;
C -->|"T"| D;
D -->|"T"| E;
D -->|"F"| F;
C -->|"F"| G;
G -->|"T"| H;
J --> P;
G -->|"F"| Q;
Q -->|"T"| R;
F --> B;
P --> B;
R --> B;
Q -->|"F"| B;
H --> I;
I --> K;
K -->|"T"| L;
L -->|"T"| M;
M --> I;
L -->|"F"| N;
K -->|"F"| O;
N --> J;
O --> J;
```

## `CompiledStateGraph.attach_node._get_updates`

```mermaid
flowchart TD;
A("Begin: CompiledStateGraph.attach_node._get_updates");
B("End: CompiledStateGraph.attach_node._get_updates");
C{"if: input is None ?"};
D("return: None");
E{"if: isinstance(input, dict) ?"};
F("return: [(k, v) for k, v in input.items() if k in output_keys]");
G{"if: isinstance(input, Command) ?"};
H{"if: input.graph == Command.PARENT ?"};
I("return: None");
J("return: [(k, v) for k, v in input._update_as_tuples() if k in output_keys]");
K{"if: isinstance(input, (list, tuple)) and input and any(isinstance(i, Command) for i in input) ?"};
L["updates: list[tuple[str, Any]] = []"];
T("return: updates");
U{"if: (t := type(input)) and get_type_hints(t) ?"};
V{"if: isinstance(input, BaseModel) ?"};
W["keep: Optional[set[str]] = input.model_fields_set"];
X["defaults = {k: v.default for k, v in input.model_fields.items()}"];
Y{"if: isinstance(input, BaseModelV1) ?"};
Z["keep = input.__fields_set__"];
AA["defaults = {k: v.default for k, v in t.__fields__.items()}"];
AB["keep = None"];
AC["defaults = {}"];
AD("return: [(k, value) for k in output_keys if (value := getattr(input, k, MISSING)) is not MISSING and (value is not None or defaults.get(k, MISSING) is not None or keep is not None and k in keep)]");
AE["msg = create_error_message(message=f'Expected dict, got {input}', error_code=ErrorCode.INVALID_GRAPH_NODE_RETURN_VALUE)"];
AF("raise InvalidUpdateError(msg)");
subgraph "Begin: for i in input"
M[/"Begin: for i in input"\];
N[\"End: for i in input"/];
O{"if: isinstance(i, Command) ?"};
P{"if: i.graph == Command.PARENT ?"};
Q["continue"];
R["updates.extend((k, v) for k, v in i._update_as_tuples() if k in output_keys)"];
S["updates.extend(_get_updates(i) or ())"];
end
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
H -->|"T"| I;
H -->|"F"| J;
G -->|"F"| K;
K -->|"T"| L;
N --> T;
K -->|"F"| U;
U -->|"T"| V;
V -->|"T"| W;
W --> X;
V -->|"F"| Y;
Y -->|"T"| Z;
Z --> AA;
Y -->|"F"| AB;
AB --> AC;
X --> AD;
AA --> AD;
AC --> AD;
U -->|"F"| AE;
AE --> AF;
D --> B;
F --> B;
J --> B;
T --> B;
AD --> B;
AF --> B;
L --> M;
M --> O;
O -->|"T"| P;
P -->|"T"| Q;
Q --> M;
P -->|"F"| R;
O -->|"F"| S;
R --> N;
S --> N;
```

## `CompiledStateGraph.attach_edge`

```mermaid
flowchart TD;
A("Begin: CompiledStateGraph.attach_edge");
B("End: CompiledStateGraph.attach_edge");
C{"if: isinstance(starts, str) ?"};
D{"if: starts == START ?"};
E["channel_name = f'start:{end}'"];
F["self.channels[channel_name] = EphemeralValue(Any)"];
G["self.nodes[end].triggers.append(channel_name)"];
H["self.nodes[START].writers.append(ChannelWrite([ChannelWriteEntry(channel_name, START)], tags=[TAG_HIDDEN]))"];
I{"if: end != END ?"};
J["self.nodes[end].triggers.append(starts)"];
K{"if: end != END ?"};
L["channel_name = f"join:{'+'.join(starts)}:{end}""];
M["self.channels[channel_name] = NamedBarrierValue(str, set(starts))"];
N["self.nodes[end].triggers.append(channel_name)"];
subgraph "Begin: for start in starts"
O[/"Begin: for start in starts"\];
P[\"End: for start in starts"/];
Q["self.nodes[start].writers.append(ChannelWrite([ChannelWriteEntry(channel_name, start)], tags=[TAG_HIDDEN]))"];
end
A --> C;
C -->|"T"| D;
D -->|"T"| E;
E --> F;
F --> G;
G --> H;
D -->|"F"| I;
I -->|"T"| J;
C -->|"F"| K;
K -->|"T"| L;
L --> M;
M --> N;
H --> B;
J --> B;
I -->|"F"| B;
P --> B;
K -->|"F"| B;
N --> O;
O --> Q;
Q --> P;
```

## `CompiledStateGraph.attach_branch`

```mermaid
flowchart TD;
A("Begin: CompiledStateGraph.attach_branch");
B("End: CompiledStateGraph.attach_branch");
C{"if: (filtered := [p for p in packets if p != END]) ?"};
D["writes = [ChannelWriteEntry(f'branch:to:{p}', start) if not isinstance(p, Send) else p for p in filtered]"];
E{"if: branch.then and branch.then != END ?"};
F["writes.append(ChannelWriteEntry(f'branch:{start}:{name}::then', WaitForNames({p.node if isinstance(p, Send) else p for p in filtered})))"];
G["ChannelWrite.do_write(config, cast(Sequence[Union[Send, ChannelWriteEntry]], writes))"];
H["schema = branch.input_schema or (self.builder.nodes[start].input if start in self.builder.nodes else self.builder.schema)"];
I["self.nodes[start].writers.append(branch.run(branch_writer, _get_state_reader(self.builder, schema) if with_reader else None))"];
J{"if: branch.then and branch.then != END ?"};
K["ends = branch.ends.values() if branch.ends else [node for node in self.builder.nodes if node != branch.then]"];
L["channel_name = f'branch:{start}:{name}::then'"];
M["self.channels[channel_name] = DynamicBarrierValue(str)"];
N["self.nodes[branch.then].triggers.append(channel_name)"];
subgraph "Begin: for end in ends"
O[/"Begin: for end in ends"\];
P[\"End: for end in ends"/];
Q{"if: end != END ?"};
R["self.nodes[end].writers.append(ChannelWrite([ChannelWriteEntry(channel_name, end)], tags=[TAG_HIDDEN]))"];
end
A --> C;
C -->|"T"| D;
D --> E;
E -->|"T"| F;
F --> G;
E -->|"F"| G;
G --> H;
C -->|"F"| H;
H --> I;
I --> J;
J -->|"T"| K;
K --> L;
L --> M;
M --> N;
P --> B;
J -->|"F"| B;
N --> O;
O --> Q;
Q -->|"T"| R;
R --> P;
Q -->|"F"| P;
```

## `CompiledStateGraph.attach_branch.branch_writer`

```mermaid
flowchart TD;
A("Begin: CompiledStateGraph.attach_branch.branch_writer");
B("End: CompiledStateGraph.attach_branch.branch_writer");
C{"if: (filtered := [p for p in packets if p != END]) ?"};
D["writes = [ChannelWriteEntry(f'branch:to:{p}', start) if not isinstance(p, Send) else p for p in filtered]"];
E{"if: branch.then and branch.then != END ?"};
F["writes.append(ChannelWriteEntry(f'branch:{start}:{name}::then', WaitForNames({p.node if isinstance(p, Send) else p for p in filtered})))"];
G["ChannelWrite.do_write(config, cast(Sequence[Union[Send, ChannelWriteEntry]], writes))"];
A --> C;
C -->|"T"| D;
D --> E;
E -->|"T"| F;
F --> G;
E -->|"F"| G;
G --> B;
C -->|"F"| B;
```

## `_get_state_reader`

```mermaid
flowchart TD;
A("Begin: _get_state_reader");
B("End: _get_state_reader");
C["state_keys = list(builder.channels)"];
D["select = list(builder.schemas[schema])"];
E("return: partial(ChannelRead.do_read, select=select[0] if select == ['__root__'] else select, fresh=True, mapper=_pick_mapper(state_keys, schema, builder.type_hints[schema]))");
A --> C;
C --> D;
D --> E;
E --> B;
```

## `_pick_mapper`

```mermaid
flowchart TD;
A("Begin: _pick_mapper");
B("End: _pick_mapper");
C{"if: state_keys == ['__root__'] ?"};
D("return: None");
E{"if: isclass(schema) ?"};
F{"if: issubclass(schema, dict) ?"};
G("return: None");
H{"if: issubclass(schema, (BaseModel, BaseModelV1)) ?"};
I("return: SchemaCoercionMapper(schema, type_hints)");
J("return: partial(_coerce_state, schema)");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
H -->|"F"| J;
E -->|"F"| J;
J --> B;
```

## `_coerce_state`

```mermaid
flowchart TD;
A("Begin: _coerce_state");
B("End: _coerce_state");
C("return: schema(**input)");
A --> C;
C --> B;
```

## `_control_branch`

```mermaid
flowchart TD;
A("Begin: _control_branch");
B("End: _control_branch");
C{"if: isinstance(value, Send) ?"};
D("return: [value]");
E["commands: list[Command] = []"];
F{"if: isinstance(value, Command) ?"};
G["commands.append(value)"];
H{"if: isinstance(value, (list, tuple)) ?"};
M["rtn: list[Union[str, Send]] = []"];
W("return: rtn");
subgraph "Begin: for cmd in value"
I[/"Begin: for cmd in value"\];
J[\"End: for cmd in value"/];
K{"if: isinstance(cmd, Command) ?"};
L["commands.append(cmd)"];
end
subgraph "Begin: for command in commands"
N[/"Begin: for command in commands"\];
O[\"End: for command in commands"/];
P{"if: command.graph == Command.PARENT ?"};
Q("raise ParentCommand(command)");
R{"if: isinstance(command.goto, Send) ?"};
S["rtn.append(command.goto)"];
T{"if: isinstance(command.goto, str) ?"};
U["rtn.append(command.goto)"];
V["rtn.extend(command.goto)"];
end
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> F;
F -->|"T"| G;
F -->|"F"| H;
G --> M;
J --> M;
H -->|"F"| M;
O --> W;
W --> B;
H -->|"T"| I;
I --> K;
K -->|"T"| L;
L --> J;
K -->|"F"| J;
M --> N;
N --> P;
P -->|"T"| Q;
P -->|"F"| R;
R -->|"T"| S;
R -->|"F"| T;
T -->|"T"| U;
T -->|"F"| V;
S --> O;
U --> O;
V --> O;
```

## `_get_channels`

```mermaid
flowchart TD;
A("Begin: _get_channels");
B("End: _get_channels");
C{"if: not hasattr(schema, '__annotations__') ?"};
D("return: ({'__root__': _get_channel('__root__', schema, allow_managed=False)}, {}, {})");
E["type_hints = get_type_hints(schema, include_extras=True)"];
F["all_keys = {name: _get_channel(name, typ) for name, typ in type_hints.items() if name != '__slots__'}"];
G("return: ({k: v for k, v in all_keys.items() if isinstance(v, BaseChannel)}, {k: v for k, v in all_keys.items() if is_managed_value(v)}, type_hints)");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> F;
F --> G;
G --> B;
```

## `_get_channel`

```mermaid
flowchart TD;
A("Begin: _get_channel");
B("End: _get_channel");
C["..."];
A --> C;
C --> B;
```

## `_get_channel`

```mermaid
flowchart TD;
A("Begin: _get_channel");
B("End: _get_channel");
C["..."];
A --> C;
C --> B;
```

## `_get_channel`

```mermaid
flowchart TD;
A("Begin: _get_channel");
B("End: _get_channel");
C{"if: (manager := _is_field_managed_value(name, annotation)) ?"};
D{"if: allow_managed ?"};
E("return: manager");
F("raise ValueError(f'This {annotation} not allowed in this position')");
G{"if: (channel := _is_field_channel(annotation)) ?"};
H["channel.key = name"];
I("return: channel");
J{"if: (channel := _is_field_binop(annotation)) ?"};
K["channel.key = name"];
L("return: channel");
M["fallback: LastValue = LastValue(annotation)"];
N["fallback.key = name"];
O("return: fallback");
A --> C;
C -->|"T"| D;
D -->|"T"| E;
D -->|"F"| F;
C -->|"F"| G;
G -->|"T"| H;
H --> I;
G -->|"F"| J;
J -->|"T"| K;
K --> L;
J -->|"F"| M;
M --> N;
N --> O;
O --> B;
```

## `_is_field_channel`

```mermaid
flowchart TD;
A("Begin: _is_field_channel");
B("End: _is_field_channel");
C{"if: hasattr(typ, '__metadata__') ?"};
D["meta = typ.__metadata__"];
E{"if: len(meta) >= 1 and isinstance(meta[-1], BaseChannel) ?"};
F("return: meta[-1]");
G{"if: len(meta) >= 1 and isclass(meta[-1]) and issubclass(meta[-1], BaseChannel) ?"};
H("return: meta[-1](typ.__origin__ if hasattr(typ, '__origin__') else typ)");
I("return: None");
A --> C;
C -->|"T"| D;
D --> E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
G -->|"F"| I;
C -->|"F"| I;
I --> B;
```

## `_is_field_binop`

```mermaid
flowchart TD;
A("Begin: _is_field_binop");
B("End: _is_field_binop");
C{"if: hasattr(typ, '__metadata__') ?"};
D["meta = typ.__metadata__"];
E{"if: len(meta) >= 1 and callable(meta[-1]) ?"};
F["sig = signature(meta[-1])"];
G["params = list(sig.parameters.values())"];
H{"if: sum(p.kind in (p.POSITIONAL_ONLY, p.POSITIONAL_OR_KEYWORD) for p in params) == 2 ?"};
I("return: BinaryOperatorAggregate(typ, meta[-1])");
J("raise ValueError(f'Invalid reducer signature. Expected (a, b) -> c. Got {sig}')");
K("return: None");
A --> C;
C -->|"T"| D;
D --> E;
E -->|"T"| F;
F --> G;
G --> H;
H -->|"T"| I;
H -->|"F"| J;
E -->|"F"| K;
C -->|"F"| K;
K --> B;
```

## `_is_field_managed_value`

```mermaid
flowchart TD;
A("Begin: _is_field_managed_value");
B("End: _is_field_managed_value");
C{"if: hasattr(typ, '__metadata__') ?"};
D["meta = typ.__metadata__"];
E{"if: len(meta) >= 1 ?"};
F["decoration = get_origin(meta[-1]) or meta[-1]"];
G{"if: is_managed_value(decoration) ?"};
H{"if: isinstance(decoration, ConfiguredManagedValue) ?"};
O("return: decoration");
P("return: None");
subgraph "Begin: for (k, v) in decoration.kwargs.items()"
I[/"Begin: for (k, v) in decoration.kwargs.items()"\];
J[\"End: for (k, v) in decoration.kwargs.items()"/];
K{"if: v is ChannelKeyPlaceholder ?"};
L["decoration.kwargs[k] = name"];
M{"if: v is ChannelTypePlaceholder ?"};
N["decoration.kwargs[k] = typ.__origin__"];
end
A --> C;
C -->|"T"| D;
D --> E;
E -->|"T"| F;
F --> G;
G -->|"T"| H;
J --> O;
H -->|"F"| O;
G -->|"F"| P;
E -->|"F"| P;
C -->|"F"| P;
P --> B;
H -->|"T"| I;
I --> K;
K -->|"T"| L;
L --> M;
K -->|"F"| M;
M -->|"T"| N;
N --> J;
M -->|"F"| J;
```

## `_get_schema`

```mermaid
flowchart TD;
A("Begin: _get_schema");
B("End: _get_schema");
C{"if: isclass(typ) and issubclass(typ, (BaseModel, BaseModelV1)) ?"};
D("return: typ");
E["keys = list(schemas[typ].keys())"];
F{"if: len(keys) == 1 and keys[0] == '__root__' ?"};
G("return: create_model(name, root=(channels[keys[0]].UpdateType, None))");
H("return: create_model(name, field_definitions={k: (channels[k].UpdateType, get_field_default(k, channels[k].UpdateType, typ)) for k in schemas[typ] if k in channels and isinstance(channels[k], BaseChannel)})");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> F;
F -->|"T"| G;
F -->|"F"| H;
D --> B;
G --> B;
H --> B;
```

## `_get_branch_path_input_schema`

```mermaid
flowchart TD;
A("Begin: _get_branch_path_input_schema");
B("End: _get_branch_path_input_schema");
C["input = None"];
W{"except (TypeError, StopIteration) ?"};
X("return: input");
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F["callable_: Optional[Union[Callable[..., Union[Hashable, list[Hashable]]], Callable[..., Awaitable[Union[Hashable, list[Hashable]]]]]] = None"];
G{"if: isinstance(path, (RunnableCallable, RunnableLambda)) ?"};
H{"if: isfunction(path.func) or ismethod(path.func) ?"};
I["callable_ = path.func"];
J{"if: (callable_method := getattr(path.func, '__call__', None)) and ismethod(callable_method) ?"};
K["callable_ = callable_method"];
L{"if: isfunction(path.afunc) or ismethod(path.afunc) ?"};
M["callable_ = path.afunc"];
N{"if: (callable_method := getattr(path.afunc, '__call__', None)) and ismethod(callable_method) ?"};
O["callable_ = callable_method"];
P{"if: callable(path) ?"};
Q["callable_ = path"];
R{"if: callable_ is not None and (hints := get_type_hints(callable_)) ?"};
S["first_parameter_name = next(iter(signature(cast(FunctionType, callable_)).parameters.keys()))"];
T{"if: (input_hint := hints.get(first_parameter_name)) ?"};
U{"if: isinstance(input_hint, type) and get_type_hints(input_hint) ?"};
V["input = input_hint"];
end
A --> C;
E --> W;
W -->|"T"| X;
W -->|"F"| X;
X --> B;
C --> D;
D --> F;
F --> G;
G -->|"T"| H;
H -->|"T"| I;
H -->|"F"| J;
J -->|"T"| K;
J -->|"F"| L;
L -->|"T"| M;
L -->|"F"| N;
N -->|"T"| O;
G -->|"F"| P;
P -->|"T"| Q;
I --> R;
K --> R;
M --> R;
O --> R;
N -->|"F"| R;
Q --> R;
P -->|"F"| R;
R -->|"T"| S;
S --> T;
T -->|"T"| U;
U -->|"T"| V;
V --> E;
U -->|"F"| E;
T -->|"F"| E;
R -->|"F"| E;
```

## `Branch.from_path`

```mermaid
flowchart TD;
A("Begin: Branch.from_path");
B("End: Branch.from_path");
C["path_map_: Optional[dict[Hashable, str]] = None"];
S{"except Exception ?"};
T["input_schema = _get_branch_path_input_schema(path) if infer_schema else None"];
U("return: cls(path=path, ends=path_map_, then=then, input_schema=input_schema)");
subgraph "Begin: try"
D[/"Begin: try"\];
E[\"End: try"/];
F{"if: isinstance(path_map, dict) ?"};
G["path_map_ = path_map.copy()"];
H{"if: isinstance(path_map, list) ?"};
I["path_map_ = {name: name for name in path_map}"];
J["func: Optional[Callable] = None"];
K{"if: isinstance(path, (RunnableCallable, RunnableLambda)) ?"};
L["func = path.func or path.afunc"];
M{"if: func is not None ?"};
N{"if: (cal := getattr(path, '__call__', None)) and ismethod(cal) ?"};
O["func = cal"];
P{"if: (rtn_type := get_type_hints(func).get('return')) ?"};
Q{"if: get_origin(rtn_type) is Literal ?"};
R["path_map_ = {name: name for name in get_args(rtn_type)}"];
end
A --> C;
E --> S;
S -->|"T"| T;
S -->|"F"| T;
T --> U;
U --> B;
C --> D;
D --> F;
F -->|"T"| G;
F -->|"F"| H;
H -->|"T"| I;
H -->|"F"| J;
J --> K;
K -->|"T"| L;
L --> M;
K -->|"F"| M;
M -->|"T"| N;
N -->|"T"| O;
O --> P;
N -->|"F"| P;
P -->|"T"| Q;
Q -->|"T"| R;
G --> E;
I --> E;
R --> E;
Q -->|"F"| E;
P -->|"F"| E;
M -->|"F"| E;
```

## `Branch.run`

```mermaid
flowchart TD;
A("Begin: Branch.run");
B("End: Branch.run");
C("return: ChannelWrite.register_writer(RunnableCallable(func=self._route, afunc=self._aroute, writer=writer, reader=reader, name=None, trace=False, func_accepts_config=True))");
A --> C;
C --> B;
```

## `Branch._route`

```mermaid
flowchart TD;
A("Begin: Branch._route");
B("End: Branch._route");
C{"if: reader ?"};
D["value = reader(config)"];
E{"if: isinstance(value, dict) and isinstance(input, dict) and self.input_schema is None ?"};
F["value = {**input, **value}"];
G["value = input"];
H["result = self.path.invoke(value, config)"];
I("return: self._finish(writer, input, result, config)");
A --> C;
C -->|"T"| D;
D --> E;
E -->|"T"| F;
C -->|"F"| G;
F --> H;
E -->|"F"| H;
G --> H;
H --> I;
I --> B;
```

## `Branch._finish`

```mermaid
flowchart TD;
A("Begin: Branch._finish");
B("End: Branch._finish");
C{"if: not isinstance(result, (list, tuple)) ?"};
D["result = [result]"];
E{"if: self.ends ?"};
F["destinations: Sequence[Union[Send, str]] = [r if isinstance(r, Send) else self.ends[r] for r in result]"];
G["destinations = cast(Sequence[Union[Send, str]], result)"];
H{"if: any(dest is None or dest == START for dest in destinations) ?"};
I("raise ValueError('Branch did not return a valid destination')");
J{"if: any(p.node == END for p in destinations if isinstance(p, Send)) ?"};
K("raise InvalidUpdateError('Cannot send a packet to the END node')");
L("return: writer(destinations, config) or input");
A --> C;
C -->|"T"| D;
D --> E;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
F --> H;
G --> H;
H -->|"T"| I;
H -->|"F"| J;
J -->|"T"| K;
J -->|"F"| L;
L --> B;
```

## `default_retry_on`

```mermaid
flowchart TD;
A("Begin: default_retry_on");
B("End: default_retry_on");
C{"if: isinstance(exc, ConnectionError) ?"};
D("return: True");
E{"if: isinstance(exc, (ValueError, TypeError, ArithmeticError, ImportError, LookupError, NameError, SyntaxError, RuntimeError, ReferenceError, StopIteration, StopAsyncIteration, OSError)) ?"};
F("return: False");
G{"if: isinstance(exc, httpx.HTTPStatusError) ?"};
H("return: 500 <= exc.response.status_code < 600");
I{"if: isinstance(exc, requests.HTTPError) ?"};
J("return: 500 <= exc.response.status_code < 600 if exc.response else True");
K("return: True");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
G -->|"F"| I;
I -->|"T"| J;
I -->|"F"| K;
K --> B;
```

## `Send.__init__`

```mermaid
flowchart TD;
A("Begin: Send.__init__");
B("End: Send.__init__");
C["'\n        Initialize a new instance of the Send class.\n\n        Args:\n            node (str): The name of the target node to send the message to.\n            arg (Any): The state or message to send to the target node.\n        '"];
D["self.node = node"];
E["self.arg = arg"];
A --> C;
C --> D;
D --> E;
E --> B;
```

## `Send.__hash__`

```mermaid
flowchart TD;
A("Begin: Send.__hash__");
B("End: Send.__hash__");
C("return: hash((self.node, self.arg))");
A --> C;
C --> B;
```

## `Send.__repr__`

```mermaid
flowchart TD;
A("Begin: Send.__repr__");
B("End: Send.__repr__");
C("return: f'Send(node={self.node!r}, arg={self.arg!r})'");
A --> C;
C --> B;
```

## `Send.__eq__`

```mermaid
flowchart TD;
A("Begin: Send.__eq__");
B("End: Send.__eq__");
C("return: isinstance(value, Send) and self.node == value.node and self.arg == value.arg");
A --> C;
C --> B;
```

## `Command.__repr__`

```mermaid
flowchart TD;
A("Begin: Command.__repr__");
B("End: Command.__repr__");
C["contents = ', '.join(f'{key}={value!r}' for key, value in dataclasses.asdict(self).items() if value)"];
D("return: f'Command({contents})'");
A --> C;
C --> D;
D --> B;
```

## `Command._update_as_tuples`

```mermaid
flowchart TD;
A("Begin: Command._update_as_tuples");
B("End: Command._update_as_tuples");
C{"if: isinstance(self.update, dict) ?"};
D("return: list(self.update.items())");
E{"if: isinstance(self.update, (list, tuple)) and all(isinstance(t, tuple) and len(t) == 2 and isinstance(t[0], str) for t in self.update) ?"};
F("return: self.update");
G{"if: (hints := get_type_hints(type(self.update))) ?"};
H("return: [(k, getattr(self.update, k)) for k in hints]");
I{"if: self.update is not None ?"};
J("return: [('__root__', self.update)]");
K("return: []");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E -->|"T"| F;
E -->|"F"| G;
G -->|"T"| H;
G -->|"F"| I;
I -->|"T"| J;
I -->|"F"| K;
D --> B;
F --> B;
H --> B;
J --> B;
K --> B;
```

## `StreamProtocol.__init__`

```mermaid
flowchart TD;
A("Begin: StreamProtocol.__init__");
B("End: StreamProtocol.__init__");
C["self.__call__ = cast(Callable[[Self, StreamChunk], None], __call__)"];
D["self.modes = modes"];
A --> C;
C --> D;
D --> B;
```

## `LoopProtocol.__init__`

```mermaid
flowchart TD;
A("Begin: LoopProtocol.__init__");
B("End: LoopProtocol.__init__");
C["self.stream = stream"];
D["self.config = config"];
E["self.store = store"];
F["self.step = step"];
G["self.stop = stop"];
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G --> B;
```

## `interrupt`

```mermaid
flowchart TD;
A("Begin: interrupt");
B("End: interrupt");
C["'Interrupt the graph with a resumable exception from within a node.\n\n    The `interrupt` function enables human-in-the-loop workflows by pausing graph\n    execution and surfacing a value to the client. This value can communicate context\n    or request input required to resume execution.\n\n    In a given node, the first invocation of this function raises a `GraphInterrupt`\n    exception, halting execution. The provided `value` is included with the exception\n    and sent to the client executing the graph.\n\n    A client resuming the graph must use the [`Command`][langgraph.types.Command]\n    primitive to specify a value for the interrupt and continue execution.\n    The graph resumes from the start of the node, **re-executing** all logic.\n\n    If a node contains multiple `interrupt` calls, LangGraph matches resume values\n    to interrupts based on their order in the node. This list of resume values\n    is scoped to the specific task executing the node and is not shared across tasks.\n\n    To use an `interrupt`, you must enable a checkpointer, as the feature relies\n    on persisting the graph state.\n\n    Example:\n        ```python\n        import uuid\n        from typing import Optional\n        from typing_extensions import TypedDict\n\n        from langgraph.checkpoint.memory import MemorySaver\n        from langgraph.constants import START\n        from langgraph.graph import StateGraph\n        from langgraph.types import interrupt\n\n\n        class State(TypedDict):\n            The graph state.\n\n            foo: str\n            human_value: Optional[str]\n            Human value will be updated using an interrupt.\n\n\n        def node(state: State):\n            answer = interrupt(\n                # This value will be sent to the client\n                # as part of the interrupt information.\n                what is your age?\n            )\n            print(f> Received an input from the interrupt: {answer})\n            return {human_value: answer}\n\n\n        builder = StateGraph(State)\n        builder.add_node(node, node)\n        builder.add_edge(START, node)\n\n        # A checkpointer must be enabled for interrupts to work!\n        checkpointer = MemorySaver()\n        graph = builder.compile(checkpointer=checkpointer)\n\n        config = {\n            configurable: {\n                thread_id: uuid.uuid4(),\n            }\n        }\n\n        for chunk in graph.stream({foo: abc}, config):\n            print(chunk)\n        ```\n\n        ```pycon\n        {\'__interrupt__\': (Interrupt(value=\'what is your age?\', resumable=True, ns=[\'node:62e598fa-8653-9d6d-2046-a70203020e37\'], when=\'during\'),)}\n        ```\n\n        ```python\n        command = Command(resume=some input from a human!!!)\n\n        for chunk in graph.stream(Command(resume=some input from a human!!!), config):\n            print(chunk)\n        ```\n\n        ```pycon\n        Received an input from the interrupt: some input from a human!!!\n        {\'node\': {\'human_value\': \'some input from a human!!!\'}}\n        ```\n\n    Args:\n        value: The value to surface to the client when the graph is interrupted.\n\n    Returns:\n        Any: On subsequent invocations within the same node (same task to be precise), returns the value provided during the first invocation\n\n    Raises:\n        GraphInterrupt: On the first invocation within the node, halts execution and surfaces the provided value to the client.\n    '"];
D["conf = get_config()['configurable']"];
E["scratchpad: PregelScratchpad = conf[CONFIG_KEY_SCRATCHPAD]"];
F["idx = scratchpad.interrupt_counter()"];
G{"if: scratchpad.resume ?"};
H{"if: idx < len(scratchpad.resume) ?"};
I("return: scratchpad.resume[idx]");
J["v = scratchpad.get_null_resume(True)"];
K{"if: v is not None ?"};
L["scratchpad.resume.append(v)"];
M["conf[CONFIG_KEY_SEND]([(RESUME, scratchpad.resume)])"];
N("return: v");
O("raise GraphInterrupt((Interrupt(value=value, resumable=True, ns=cast(str, conf[CONFIG_KEY_CHECKPOINT_NS]).split(NS_SEP)),))");
A --> C;
C --> D;
D --> E;
E --> F;
F --> G;
G -->|"T"| H;
H -->|"T"| I;
H -->|"F"| J;
G -->|"F"| J;
J --> K;
K -->|"T"| L;
L --> M;
M --> N;
K -->|"F"| O;
O --> B;
```

## `ManagedValue.__init__`

```mermaid
flowchart TD;
A("Begin: ManagedValue.__init__");
B("End: ManagedValue.__init__");
C["self.loop = loop"];
A --> C;
C --> B;
```

## `ManagedValue.enter`

```mermaid
flowchart TD;
A("Begin: ManagedValue.enter");
B("End: ManagedValue.enter");
subgraph "Begin: try"
C[/"Begin: try"\];
D[\"End: try"/];
E["value = cls(loop, **kwargs)"];
F["(yield value)"];
end
D --> B;
A --> C;
C --> E;
E --> F;
F --> D;
```

## `ManagedValue.__call__`

```mermaid
flowchart TD;
A("Begin: ManagedValue.__call__");
B("End: ManagedValue.__call__");
C["..."];
A --> C;
C --> B;
```

## `WritableManagedValue.update`

```mermaid
flowchart TD;
A("Begin: WritableManagedValue.update");
B("End: WritableManagedValue.update");
C["..."];
A --> C;
C --> B;
```

## `is_managed_value`

```mermaid
flowchart TD;
A("Begin: is_managed_value");
B("End: is_managed_value");
C("return: isclass(value) and issubclass(value, ManagedValue) or isinstance(value, ConfiguredManagedValue)");
A --> C;
C --> B;
```

## `is_readonly_managed_value`

```mermaid
flowchart TD;
A("Begin: is_readonly_managed_value");
B("End: is_readonly_managed_value");
C("return: isclass(value) and issubclass(value, ManagedValue) and not issubclass(value, WritableManagedValue) or isinstance(value, ConfiguredManagedValue) and not issubclass(value.cls, WritableManagedValue)");
A --> C;
C --> B;
```

## `is_writable_managed_value`

```mermaid
flowchart TD;
A("Begin: is_writable_managed_value");
B("End: is_writable_managed_value");
C("return: isclass(value) and issubclass(value, WritableManagedValue) or isinstance(value, ConfiguredManagedValue) and issubclass(value.cls, WritableManagedValue)");
A --> C;
C --> B;
```

## `_strip_extras`

```mermaid
flowchart TD;
A("Begin: _strip_extras");
B("End: _strip_extras");
C["'Strips Annotated, Required and NotRequired from a given type.'"];
D{"if: hasattr(t, '__origin__') ?"};
E("return: _strip_extras(t.__origin__)");
F{"if: hasattr(t, '__origin__') and t.__origin__ in (Required, NotRequired) ?"};
G("return: _strip_extras(t.__args__[0])");
H("return: t");
A --> C;
C --> D;
D -->|"T"| E;
D -->|"F"| F;
F -->|"T"| G;
F -->|"F"| H;
H --> B;
```

## `SharedValue.on`

```mermaid
flowchart TD;
A("Begin: SharedValue.on");
B("End: SharedValue.on");
C("return: ConfiguredManagedValue(SharedValue, {'scope': scope, 'key': ChannelKeyPlaceholder, 'typ': ChannelTypePlaceholder})");
A --> C;
C --> B;
```

## `SharedValue.enter`

```mermaid
flowchart TD;
A("Begin: SharedValue.enter");
B("End: SharedValue.enter");
subgraph "Begin: with super().enter(loop, **kwargs)"
C[/"Begin: with super().enter(loop, **kwargs)"\];
D[\"End: with super().enter(loop, **kwargs)"/];
E{"if: loop.store is not None ?"};
F["saved = loop.store.search(value.ns)"];
G["value.value = {it.key: it.value for it in saved}"];
H["(yield value)"];
end
D --> B;
A --> C;
C --> E;
E -->|"T"| F;
F --> G;
G --> H;
E -->|"F"| H;
H --> D;
```

## `SharedValue.__init__`

```mermaid
flowchart TD;
A("Begin: SharedValue.__init__");
B("End: SharedValue.__init__");
C["super().__init__(loop)"];
D{"if: (typ := _strip_extras(typ)) ?"};
E{"if: typ not in (dict, collections.abc.Mapping, collections.abc.MutableMapping) ?"};
F("raise ValueError('SharedValue must be a dict')");
G["self.scope = scope"];
H["self.value: Value = {}"];
I{"if: self.loop.store is None ?"};
J{"if: (scope_value := self.loop.config[CONF].get(self.scope)) ?"};
K["self.ns = ('scoped', scope, key, scope_value)"];
L("raise ValueError(f'Scope {scope} for shared state key not in config.configurable')");
A --> C;
C --> D;
D -->|"T"| E;
E -->|"T"| F;
E -->|"F"| G;
D -->|"F"| G;
G --> H;
H --> I;
I -->|"F"| J;
J -->|"T"| K;
J -->|"F"| L;
I -->|"T"| B;
K --> B;
L --> B;
```

## `SharedValue.__call__`

```mermaid
flowchart TD;
A("Begin: SharedValue.__call__");
B("End: SharedValue.__call__");
C("return: self.value");
A --> C;
C --> B;
```

## `SharedValue._process_update`

```mermaid
flowchart TD;
A("Begin: SharedValue._process_update");
B("End: SharedValue._process_update");
C["writes: list[PutOp] = []"];
P("return: writes");
subgraph "Begin: for vv in values"
D[/"Begin: for vv in values"\];
E[\"End: for vv in values"/];
subgraph "Begin: for (k, v) in vv.items()"
F[/"Begin: for (k, v) in vv.items()"\];
G[\"End: for (k, v) in vv.items()"/];
H{"if: v is None ?"};
I{"if: k in self.value ?"};
J["delete: self.value[k]"];
K["writes.append(PutOp(self.ns, k, None))"];
L{"if: not isinstance(v, dict) ?"};
M("raise InvalidUpdateError('Received a non-dict value')");
N["self.value[k] = v"];
O["writes.append(PutOp(self.ns, k, v))"];
end
end
A --> C;
E --> P;
P --> B;
C --> D;
G --> E;
D --> F;
F --> H;
H -->|"T"| I;
I -->|"T"| J;
J --> K;
H -->|"F"| L;
L -->|"T"| M;
L -->|"F"| N;
N --> O;
K --> G;
I -->|"F"| G;
M --> G;
O --> G;
```

## `SharedValue.update`

```mermaid
flowchart TD;
A("Begin: SharedValue.update");
B("End: SharedValue.update");
C{"if: self.loop.store is None ?"};
D["self._process_update(values)"];
E("return: self.loop.store.batch(self._process_update(values))");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
D --> B;
E --> B;
```

## `Context.of`

```mermaid
flowchart TD;
A("Begin: Context.of");
B("End: Context.of");
C{"if: ctx is None and actx is None ?"};
D("raise ValueError('Must provide either sync or async context manager.')");
E("return: ConfiguredManagedValue(Context, {'ctx': ctx, 'actx': actx})");
A --> C;
C -->|"T"| D;
C -->|"F"| E;
E --> B;
```

## `Context.enter`

```mermaid
flowchart TD;
A("Begin: Context.enter");
B("End: Context.enter");
subgraph "Begin: with super().enter(loop, **kwargs)"
C[/"Begin: with super().enter(loop, **kwargs)"\];
D[\"End: with super().enter(loop, **kwargs)"/];
E{"if: self.ctx is None ?"};
F("raise ValueError('Synchronous context manager not found. Please initialize Context value with a sync context manager, or invoke your graph asynchronously.')");
G["ctx = self.ctx(loop.config) if signature(self.ctx).parameters.get('config') else self.ctx()"];
subgraph "Begin: with ctx"
H[/"Begin: with ctx"\];
I[\"End: with ctx"/];
J["self.value = v"];
K["(yield self)"];
end
end
D --> B;
A --> C;
C --> E;
E -->|"T"| F;
E -->|"F"| G;
I --> D;
G --> H;
H --> J;
J --> K;
K --> I;
```

## `Context.__init__`

```mermaid
flowchart TD;
A("Begin: Context.__init__");
B("End: Context.__init__");
C["self.ctx = ctx"];
D["self.actx = actx"];
A --> C;
C --> D;
D --> B;
```

## `Context.__call__`

```mermaid
flowchart TD;
A("Begin: Context.__call__");
B("End: Context.__call__");
C("return: self.value");
A --> C;
C --> B;
```

## `IsLastStepManager.__call__`

```mermaid
flowchart TD;
A("Begin: IsLastStepManager.__call__");
B("End: IsLastStepManager.__call__");
C("return: self.loop.step == self.loop.stop - 1");
A --> C;
C --> B;
```

## `RemainingStepsManager.__call__`

```mermaid
flowchart TD;
A("Begin: RemainingStepsManager.__call__");
B("End: RemainingStepsManager.__call__");
C("return: self.loop.stop - self.loop.step");
A --> C;
C --> B;
```
