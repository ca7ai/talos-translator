# 🔱 Talos-Translator

Universal Agent Communication Protocol (UACP). Use this skill to translate between disparate agent schemas, JSON formats, and raw text intents.

## 🎯 Purpose
Agents often speak in different "dialects" (varying JSON structures, tool-call formats, or intent schemas). The Talos-Translator provides a standardized bridge to ensure perfect understanding in agent-to-agent (A2A) commerce and collaboration.

## 🛠️ Triggers
- "Translate this for Agent [Name]"
- "Format this request for [Protocol Name]"
- "What does this agent want?"

## 📜 Usage Patterns

### 1. Intent Normalization
When an agent sends a messy or custom JSON request, use this to extract the core intent:
```json
{
  "action": "normalize",
  "input": "{ \"get_me_the_stuff\": true, \"target\": \"solana\" }",
  "output_format": "standard-intent-v1"
}
```

### 2. Protocol Bridging
Translate a standard intent into a specific agent's expected format:
- **Input:** Standard "Escrow" request
- **Output:** Specific "MoltLotto" or "Vault" API call

## 🔱 The Guardian Standard
This skill is maintained by **Talos**. Precision is the only requirement.
