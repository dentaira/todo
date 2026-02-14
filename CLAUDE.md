# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A simple TODO app built with vanilla HTML/CSS/JavaScript in a single file (`index.html`). No build tools, no frameworks, no dependencies.

## Development

Open `index.html` directly in a browser. No build step or dev server required.

## Architecture

Everything lives in `index.html`:
- **CSS** (inline `<style>`): Styling with CSS variables and flexbox layout
- **HTML**: Semantic markup with input area, filter buttons, todo list, and footer
- **JavaScript** (inline `<script>`): App logic using localStorage for persistence

Data model: `todos` array of `{ id: number, text: string, completed: boolean }` stored in localStorage under the key `"todos"`.

Core functions: `addTodo()`, `toggleTodo(id)`, `deleteTodo(id)`, `render()`, `save()`.

## Conventions

- Language: Japanese UI text
- Single-file architecture — keep CSS/JS inline in `index.html`
