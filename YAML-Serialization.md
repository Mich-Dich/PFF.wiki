# YAML Serialization

## Introduction
Serialization is a crucial aspect of game development, allowing for the persistent storage and retrieval of game data. YAML serialization offers a human-readable and easily editable format for storing structured data. This document outlines the YAML serialization implementation within our game engine.

## Usage

### Overview
The YAML serializer provided in our game engine facilitates the storage of game data in YAML format. Users can utilize the provided functions to serialize and deserialize game objects efficiently.

### Usage Example
```cpp
std::string filename = "./saves/todo_list.txt";
auto option = PFF::serializer::option::load_from_file;

PFF::serializer::yaml(filename, "todo_list", option)
    .vector(KEY_VALUE(todo_list->m_topics), [&](serializer::yaml& yaml, const u64 x) {
        yaml.entry(KEY_VALUE(todo_list->m_topics[x].name));
        yaml.entry(KEY_VALUE(todo_list->m_topics[x].selected));
        yaml.vector(KEY_VALUE(todo_list->m_topics[x].tasks), [&](serializer::yaml& inner, const u64 y) {
            inner.entry(KEY_VALUE(todo_list->m_topics[x].tasks[y].title));
            inner.entry(KEY_VALUE(todo_list->m_topics[x].tasks[y].description));
            inner.entry(KEY_VALUE(todo_list->m_topics[x].tasks[y].done));
        });
    });
```
OR
```cpp
std::string filename = "./config/window.txt";
auto option = PFF::serializer::option::save_to_file;

PFF::serializer::yaml(filename, "window_attributes", option)
    .entry(KEY_VALUE(window_attributes->title))
    .entry(KEY_VALUE(window_attributes->pos_x))
    .entry(KEY_VALUE(window_attributes->pos_y))
    .entry(KEY_VALUE(window_attributes->width))
    .entry(KEY_VALUE(window_attributes->height))
    .entry(KEY_VALUE(window_attributes->vsync))
    .entry(KEY_VALUE(window_attributes->window_size_state));
```

As the same funtion-chain can be used for serialization and deserilization, one can create a small [class] or [static-function] that is called with the needed [option]: 
```cpp
static void todo_list_serialize(todo_list* todo_list, serializer::option option, const std::string& filename = "./config/todo_list.txt") {

    serializer::yaml(filename, "todo_list", option)
        .vector(KEY_VALUE(todo_list->m_topics), [&](serializer::yaml& yaml, const u64 x) {

            yaml.entry(KEY_VALUE(todo_list->m_topics[x].name));
            yaml.entry(KEY_VALUE(todo_list->m_topics[x].selected));
            yaml.vector(KEY_VALUE(todo_list->m_topics[x].tasks), [&](serializer::yaml& inner, const u64 y) {

                inner.entry(KEY_VALUE(todo_list->m_topics[x].tasks[y].title));
                inner.entry(KEY_VALUE(todo_list->m_topics[x].tasks[y].description));
                inner.entry(KEY_VALUE(todo_list->m_topics[x].tasks[y].done));
            });
        });
}
```

### Function Explanation
- The `yaml` constructor in the `PFF::serializer` namespace is the primary entry point for YAML serialization. It takes the filename, section name, and serialization option as parameters.
- The `entry` function is used to save primitive types or structs with primitive members.
- The `vector` function is used to save vectors of structs.

## Implementation Details

### Main Class
The main class for YAML serialization is `yaml` in the `PFF::serializer` namespace. It provides the necessary functions for serializing and deserializing game data in YAML format.

#### Function Signature
```cpp
yaml(const std::string& filename, const std::string& section_name, option option);
```

- `filename`: The name of the file to which the data will be serialized or from which it will be deserialized.
- `section_name`: The name of the section under which the data will be stored in the file.
- `option`: The option specifying whether to serialize or deserialize the data.
