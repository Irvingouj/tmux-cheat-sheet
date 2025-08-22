# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page static HTML tmux cheat sheet application. The project consists of a single `index.html` file that provides an interactive reference for tmux commands with customizable prefix key functionality.

## Architecture

- **Single-file application**: All HTML, CSS, and JavaScript are contained in `index.html`
- **Client-side only**: No build process, server, or external dependencies
- **Responsive design**: CSS Grid layout with mobile-responsive breakpoints
- **Local storage**: Uses browser localStorage to persist user's custom prefix key preference
- **Interactive features**: JavaScript handles prefix key customization and dynamic command updates

## Key Components

- **CSS**: Embedded styles using modern CSS Grid, gradients, and responsive design
- **HTML structure**: Semantic sections for different tmux command categories
- **JavaScript functionality**: 
  - Prefix key customization with localStorage persistence
  - Dynamic command text updates when prefix changes
  - Simple prompt-based UI for prefix modification

## Development

Since this is a static HTML file, development is straightforward:
- Open `index.html` directly in a browser to test changes
- No build process or package manager required
- Changes can be made directly to the single file

## File Structure

The application organizes tmux commands into logical sections:
- Session Management
- Window Management  
- Pane Management
- Copy Mode

Each section uses a consistent table structure with command and description columns.