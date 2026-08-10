# Event Modeling Specification — JSON Schema

This repository provides the **official JSON Schema definition** for the *Event Modeling Specification*.  
It defines the structure of event-modeled systems, including slices, commands, events, projections, screens, automations, and specifications.

🧩 **Schema file:** [`eventmodeling.schema.json`](./eventmodeling.schema.json)

🔗 **Tooling:** [https://app.eventmodelers.ai](https://app.eventmodelers.ai)

---

## 🌍 Purpose

The goal of this schema is to provide a **machine-readable contract** for Event Modeling tools and platforms.  
It ensures consistent structure, validation, and interoperability between modeling tools, visual editors, and code generators.

The schema defines how each concept in an Event Model (like a *Slice*, *Command*, or *Event*) should be represented in JSON.

This schema is used by the [Event Modelers Tooling](https://app.eventmodelers.ai) to:
- validate event models created in the UI  
- export and import complete models  
- enable automation, prototype generation, and integration with downstream systems

---

## 📘 Schema Overview

The schema describes one top-level object with the following structure:

```json
{
  "slices": [ { ... } ]
}
```

Each **slice** groups related model elements that represent one vertical part of the system (for example: *Submit Cart*, *Fulfill Order*, *Publish Cart*).

### Key Definitions

| Definition | Description |
|-------------|-------------|
| `Slice` | A vertical model slice containing commands, events, read models, and automations |
| `Element` | A single model element (Command, Event, Read Model, Screen, or Automation) |
| `Specification` | A behavior specification describing *given/when/then* examples |
| `Field` | A typed attribute belonging to a command, event, or projection |
| `Dependency` | A link between elements indicating message flow |
| `Actor` | Represents a system user or external system interacting with commands |
| `ScreenImage` | A UI representation of a screen |
| `Table` | A structured view used by projections or read models |

---

## 🧩 Example (Simplified)

A minimal valid JSON document might look like:

```json
{
  "slices": [
    {
      "id": "submit-cart",
      "title": "Submit Cart",
      "status": "Created",
      "context": "Shop",
      "sliceType": "STATE_CHANGE",
      "commands": [
        {
          "id": "submit-cart",
          "title": "Submit Cart",
          "type": "COMMAND",
          "fields": [],
          "dependencies": []
        }
      ],
      "events": [
        {
          "id": "cart-submitted",
          "title": "Cart Submitted",
          "type": "EVENT",
          "fields": [],
          "dependencies": []
        }
      ],
      "readmodels": [],
      "screens": [],
      "processors": [],
      "tables": [],
      "specifications": []
    }
  ]
}
```

You can use this file to **validate** that your event model matches the official structure.

---

## 🧰 Usage

### Validate a model file

You can validate a model JSON file against this schema using any JSON Schema validator.

#### Using `ajv-cli`

```bash
npm install -g ajv-cli
ajv validate -s eventmodeling.schema.json -d my-model.json
```

If your model file is valid, `ajv` will print:

```
my-model.json valid
```

Otherwise, it will report structural issues.

---

## 🧭 Compatibility

- **JSON Schema Draft:** 07  
- **File extension:** `.json`  
- **Validation tools tested:** `ajv`, `jsonschema`, `python-jsonschema`

---

## 📄 License

This schema is licensed under the **MIT License**.  
You are free to use, adapt, and distribute it in your own tools and workflows.

---

## 🙌 Contributing

Contributions and feedback are welcome.  
If you use this schema in your tooling, integrations, or visual editors, feel free to open a Pull Request or share your use case.

---

## 🔗 Links

Event Modelers is a platform for designing AI-ready software through visual, executable Event Models — turning traditional user stories into event-driven blueprints that align business, engineering, and AI agents, and stay in sync between specification and implementation.

- **Tooling:** [app.eventmodelers.ai](https://app.eventmodelers.ai)  
- **Documentation:** [app.eventmodelers.ai/documentation](https://app.eventmodelers.ai/documentation)  
- **Online Course:** [eventosourcingcourse.com](https://eventosourcingcourse.com)  
- **Agentic Engineer Program:** [eventmodelers.ai/agentic-engineer-course](https://www.eventmodelers.ai/agentic-engineer-course/)
- **Event Modeling Website:** [www.eventmodelers.ai](https://www.eventmodelers.ai)  
- **Blog:** [eventmodelers.ai/docs/blog](https://www.eventmodelers.ai/docs/blog)  
- **Videos:** [eventmodelers.ai/docs/basic-modeling-topics/videos](https://www.eventmodelers.ai/docs/basic-modeling-topics/videos)  
- **Podcast:** [eventmodelers.ai/docs/podcast](https://www.eventmodelers.ai/docs/podcast)  
- **Newsletter:** [newsletter.nebulit.de](https://newsletter.nebulit.de)  
- **Use Cases:** [eventmodelers.ai/use-cases](https://www.eventmodelers.ai/use-cases)  
- **Event Modeling Book:** [eventmodelers.ai/eventmodeling-book](https://www.eventmodelers.ai/eventmodeling-book)  
- **Cheat Sheet:** [eventmodelers.ai/cheatsheet](https://www.eventmodelers.ai/cheatsheet)  
- **Model Catalog:** [app.eventmodelers.ai/catalog](https://app.eventmodelers.ai/catalog)  
- **JSON Schema Reference:** [https://json-schema.org/specification.html](https://json-schema.org/specification.html)

---

Made with ❤️ to make Event Modeling interoperable and verifiable.
