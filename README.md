# 🧮 Interactive ABAP Selection Screen Calculator

An enterprise-ready SAP ABAP Classical Report application showcasing interactive procedural processing layouts, event-driven flow logic, and dynamic runtime computations.

## 🚀 Architectural UI Layout (Screen 500)
The application dynamically invokes a secondary selection screen runtime interface (`Screen 500`) with functional control matrices:

```text
┌────────────────────────────────────────────────────────┐
│  Inputs:   [ p_inp1 (INT2) ]     [ p_inp2 (INT2) ]      │
├────────────────────────────────────────────────────────┤
│                     [ SCREEN 500 ]                     │
│  [ Add ]     [ Subtract ]    [ Multiply ]    [ Division ]│
└────────────────────────────────────────────────────────┘
