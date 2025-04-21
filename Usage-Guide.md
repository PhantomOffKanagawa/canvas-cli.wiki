# Usage Guide

This guide explains how to use CanvasLMS-CLI effectively for managing your Canvas assignments and submissions.

## Command Overview

CanvasLMS-CLI provides several commands to interact with Canvas:

- [`config`](#configuration-commands): Manage configuration settings
- [`init`](#project-initialization): Set up a project directory for a specific assignment
- [`push`](#submitting-assignments): Submit files to Canvas assignments
- [`pull`](#downloading-assignment-content-coming-soon): Download assignment descriptions and files (coming soon)
- [`status`](#view-local-status): Check status of courses and assignments
- [`help`](#global-options): Display help information

> [!TIP]
> Many commands support a `--tui` option for a text-based user interface, making it easier to select courses and assignments without needing to remember IDs. \
> This includes `status` and `init` commands.

## Global Options

These options work with all commands:

```bash
--help       Display help for a specific command
--version    Display version information
```

## Configuration Commands

The `config` command manages your Canvas API credentials and preferences.

### List Configuration

```bash
# List global configuration
canvas config --global list

# List project-specific configuration
canvas config --local list
```

### Get a Specific Setting

```bash
# Get the API token from global config
canvas config --global get token

# Get the default upload file from local config
canvas config --local get default_upload
```

### Set a Configuration Value

```bash
# Set the Canvas host in global config
canvas config --global set host canvas.instructure.com

# Set the default upload file in local config
canvas config --local set default_upload assignment.py
```

### Unset a Configuration Value

```bash
# Remove an entry from global config
canvas config --global unset unused_setting
```

## Project Initialization

The `init` command helps set up a project directory with Canvas course and assignment information.

```bash
canvas init
```

This starts an interactive prompt to select:
1. Course from your enrolled courses
2. Assignment from the selected course
3. Default file for submission

You can also specify these directly with optional flags:

```bash
canvas init -cid 12345 -aid 67890 -f solution.py
```

Where:
- `-cid` or `--course_id`: Canvas course ID
- `-aid` or `--assignment_id`: Canvas assignment ID
- `-f` or `--file`: Default file for submission

## Submitting Assignments

The `push` command submits files to Canvas assignments.

### Submit from an Initialized Project

If you're in a directory initialized with `canvas init`:

```bash
# Submit the default file
canvas push

# Submit a different file
canvas push -f different_solution.py
```

### Submit from Any Directory

```bash
# Submit with explicit course and assignment IDs
canvas push -cid 12345 -aid 67890 -f path/to/submission.py
```

## Viewing Assignment Status

The `status` command displays information about courses and assignments.

### View Local Status

In an initialized project directory:

```bash
canvas status
```

This shows details about the current assignment including:
- Due date
- Submission status
- Allowed file types
- Description (if available)

### View Course Details

```bash
canvas status --course_details
```

### View Global Status

```bash
# Show all courses
canvas status all
```

## Downloading Assignment Content (Coming Soon)

The `pull` command will allow you to download assignment descriptions, instructions, and related files.

```bash
# Basic usage (download to README.md by default)
canvas pull -cid 12345 -aid 67890

# Specify output file
canvas pull -cid 12345 -aid 67890 -o instructions.md

# Download to a specific directory
canvas pull -cid 12345 -aid 67890 -od ./assignment_files

# Download PDF attachments
canvas pull -cid 12345 -aid 67890 -pdf

# Convert HTML to better Markdown
canvas pull -cid 12345 -aid 67890 -convert

# Fix Canvas file links to be downloadable
canvas pull -cid 12345 -aid 67890 -cdl
```

Planned options include:
- `-o`, `--output`: Output filename (default: README.md)
- `-od`, `--output-directory`: Directory for downloaded files
- `-pdf`: Download linked PDFs
- `-html`: Keep HTML format instead of converting to Markdown
- `-cdl`, `--convert-links`: Add clean download links for Canvas files
- `-dla`, `--download-all`: Download all linked files

## Interactive Mode (TUI)

Many commands support an interactive Terminal UI mode with the `-t` or `--tui` flag:

```bash
canvas init -t
canvas status -t
```

This provides an easier way to browse and select courses and assignments when you don't know their IDs.

## Finding Course and Assignment IDs

Course and Assignment IDs appear in Canvas URLs:

- Course ID: `https://canvas.instructure.com/courses/12345`
- Assignment ID: `https://canvas.instructure.com/courses/12345/assignments/67890`

## Command Cheat Sheet

| Task | Command |
|------|---------|
| Configure API token | `canvas config --global set token YOUR_TOKEN` |
| Initialize a project | `canvas init` |
| Submit an assignment | `canvas push` |
| Check assignment status | `canvas status` |
| List all courses | `canvas status all` |
| Get help | `canvas --help` |

## Tips and Best Practices

1. **Always initialize a project directory** for each assignment to streamline submissions
2. **Use the TUI mode** when you're unsure which course or assignment to select
3. **Regular submissions** help track your progress, even if you're not finished

## Error Messages and Troubleshooting

| Error | Possible Solution |
|-------|-------------------|
| "Authentication failed" | Check your API token configuration |
| "Course not found" | Verify the course ID or your enrollment |
| "File not found" | Check the file path you're trying to submit |