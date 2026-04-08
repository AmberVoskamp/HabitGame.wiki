Welcome to the official Unity Code Bible for the Habit Game project.

This document serves as the primary technical roadmap for all developers. By following these guidelines, we ensure that our codebase remains clean, readable, and maintainable—qualities that are essential for a long-term research project.

## The Rule of Three
**The Rule of Three:**
> If you write the same logic **twice**, copy-paste is fine. If you write it a **third time**, it must be refactored into its own method or class.

## Naming convention

| **Element** | **Convention** | **Example** |
| :--- | :----: | ---: |
| Classes / Methods | PascalCase | `PlayerController`|
| Enum / Structs | PascalCase | `PlayerLevel`|
| Methods | PascalCase | `CalculateDamage()` |
| Public Variables | PascalCase| `CurrentHealth` |
| Private Variables | camelCase + prefix | `_moveSpeed` |
| Local Variables | camelCase | `targetPosition` |
| Constants | SCREAMING_SNAKE | `MAX_INVENTORY_SIZE` |

### ⚠️Naming convention don'ts 
- Don't abbreviate
- Avoid vague names
- Be specific
- Be consistent

## Control Flow & Syntax
### 1.1 Braces `{ }` Rule
**Never omir braces.** Even for one-line statements, braces must be used to ensure future-proofing and readability.

```
// ✅ GOOD
if (isGameOver)
{
    RestartLevel();
}

// ❌ BAD
if (isGameOver) RestartLevel();
```

### 1.2 Switch Usage
- **Switch Expressions:** Use for simple value assignments or returns (The "Short Switch").
- **Switch Statements:** Use for complex logic flow. Always include a `default` case with a warning.
```
// ✅ GOOD: Expression for assignment
string soundName = surfaceType switch
{
    Surface.Grass => "Footstep_Grass",
    Surface.Wood  => "Footstep_Wood",
    _             => "Footstep_Default"
};

// ✅ GOOD: Statement for logic
switch (gameState)
{
    case State.Menu:
        LoadMenu();
        break;
    default:
        Debug.LogError($"Unhandled state: {gameState}");
        break;
}
```