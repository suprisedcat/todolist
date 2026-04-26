---
name: react-native-best-practices
description: A basic skill that defines best practices for creating components and managing state in this Expo React Native project.
---

# React Native Best Practices Skill

Welcome to your first skill! This skill provides the AI agent with specific guidance tailored for Android/React Native development.

## When to use this skill
- When the user asks to create or modify React Native UI components.
- When writing layout or styling code.
- When handling state in `App.js` or component files.

## Instructions
1. **Directory Structure**: Always place new UI components in the `components/` directory and utility functions in the `utils/` directory.
2. **Styling**: Always use `StyleSheet.create` from `react-native` for styling components. Avoid inline styles where possible for better performance on Android devices.
3. **Functional Components**: Use functional components with hooks (`useState`, `useEffect`) rather than class components.
4. **Platform Specifics**: If an Android-specific tweak is needed, use `Platform.OS === 'android'` from the `react-native` package.

## Next Steps
You can expand this skill by adding:
- A `scripts/` folder with bash scripts or Node scripts to automate Android builds.
- A `references/` folder with code snippets or JSON examples for UI guidelines.
- An `assets/` folder for template designs.
