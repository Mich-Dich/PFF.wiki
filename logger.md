# Logger System
The logger system in the PFF engine is designed to provide a flexible and efficient way to log messages from various parts of the application. It supports multiple severity levels and can log messages to both console and file outputs. This document will provide an in-depth look at the key components and their functionalities.

## Logger Severity Levels
The logger defines several severity levels to categorize log messages. These levels help in filtering and managing log output effectively.

- **Severity Levels:**
  - `Trace`: The lowest level, used for tracing program execution.
  - `Debug`: Used for detailed debug information.
  - `Info`: Informational messages that highlight progress.
  - `Warn`: Messages for potentially harmful situations.
  - `Error`: Error events that might still allow the application to continue.
  - `Fatal`: Severe error events that lead to application shutdown.

## Logger Initialization
The logger will be initialized by the engine, as user you just need to use it as you need it

## Logging Messages
The logger provides a macro-based interface for logging messages at different severity levels. This allows for easy and consistent logging throughout the application.

### Logging Macros
- **Fatal Log:**
  ```cpp
  u32 test_int = 42;
  f64 test_double = 3.1415;

  LOG(Fatal, "This is a fatal error message. test_double: " << test_double);
  LOG(Error, "This is an error message. test_double: " << test_double);
  LOG(Warn, "This is a warning message.");
  LOG(Info, "This is an informational message.");
  LOG(Debug, "This is a debug message.");
  LOG(Trace, "This is a trace message.");
  ```

## Changing Log Format
The log message format can be customized using the `set_format` function. This allows developers to define how log messages are structured.

### Set Format Function
```cpp
void set_format(const std::string& new_format);
```
- **Example:**
```cpp
PFF::logger::set_format("[$B$T:$J  $L$X  $A  $F:$G$E] $C$Z");
```

### Format Tags
The format of log messages can be customized with the following tags:

- **Time and Date:**
  - `$T`: Time in `hh:mm:ss`.
  - `$H`: Hour in `hh`.
  - `$M`: Minute in `mm`.
  - `$S`: Second in `ss`.
  - `$J`: Milliseconds in `jjj`.
  - `$N`: Date in `yyyy:mm:dd`.
  - `$Y`: Year in `yyyy`.
  - `$O`: Month in `mm`.
  - `$D`: Day in `dd`.

- **Source Information:**
  - `$Q`: Thread ID or associated label.
  - `$F`: Full function name (e.g., `application::main`).
  - `$P`: Only function name (e.g., `main`).
  - `$A`: File name (e.g., `main.cpp`).
  - `$I`: Only file name (e.g., `main.cpp`).
  - `$G`: Line number (e.g., `1`, `42`).

- **Log Level:**
  - `$L`: Log level (e.g., `[TRACE]`, `[DEBUG]`, etc.).

- **Formatting:**
  - `$X`: Alignment, adds space for "INFO" & "WARN".
  - `$B`: Color begin, starts color formatting.
  - `$E`: Color end, resets color formatting.
  - `$C`: The message content to be logged.
  - `$Z`: New line, adds a new line in the message format.

## Thread Labeling
The logger supports labeling threads for easier identification in logs. This is useful for multi-threaded applications.

### Registering a Thread Label
```cpp
void register_label_for_thread(const std::string& thread_label, std::thread::id thread_id = std::this_thread::get_id());
```
- **Example: call this from the thread that you want to label or supply it with the Thread-ID to label**
```cpp
PFF::logger::register_label_for_thread("MainThread");
```

### Unregistering a Thread Label
```cpp
void unregister_label_for_thread(std::thread::id thread_id = std::this_thread::get_id());
```

## Example Usage
Here is an example of how to use the logger in an application:

```cpp
void function_in_your_project() {

    // Log messages
    LOG(Info, "Application started.");
    LOG(Debug, "Debugging application...");
    
    // Register thread label
    PFF::logger::register_label_for_thread("main_thread");

    // Log an error
    LOG(Error, "An error occurred while processing data.");
}
```

## Conclusion
The logger system in the PFF engine provides a robust and flexible way to handle logging across the application. By utilizing severity levels, customizable formats, and thread labeling, developers can effectively manage log output and improve debugging and monitoring capabilities.