---
title: Home Tasks
---

Shows a [Home Tasks](https://github.com/L3t4l3s/home-tasks) list on your satellite with the full Home Tasks card: priorities, tags, sub-tasks, due dates, reminders, assigned persons and images. Tasks can be ticked off, edited and added right on the screen.

![Home Tasks view](./home-tasks-screenshot.png)

This is a community contribution authored by user [L3t4l3s (Github)](https://github.com/L3t4l3s). Support can be obtained through the [Home Tasks issues](https://github.com/L3t4l3s/home-tasks/issues) on Github.

:::tip[Matching blueprints]
There are three blueprints to go with this view: ask for your tasks, add tasks by voice, and get reminders on your satellites. See [Home Tasks custom sentences](../cc-sentences/home-tasks.md).
:::

## Prerequisites

- View Assist integration and dashboard
- The [Home Tasks](https://github.com/L3t4l3s/home-tasks#installation) integration with at least one list. Install it from the Home Assistant Marketplace, or from HACS on Home Assistant versions before 2026.11

## Installation

### 1. Save the view

Save [hometasks.yaml](https://github.com/L3t4l3s/home-tasks/blob/main/docs/view-assist/hometasks.yaml) on your Home Assistant server as `/config/view_assist/views/hometasks/hometasks.yaml`, for example from the Terminal add-on:

```bash
mkdir -p /config/view_assist/views/hometasks && wget -O /config/view_assist/views/hometasks/hometasks.yaml https://raw.githubusercontent.com/L3t4l3s/home-tasks/main/docs/view-assist/hometasks.yaml
```

### 2. Load it into the dashboard

Run this action under **Developer tools → Actions** in YAML mode:

```yaml
action: view_assist.load_asset
data:
  asset_class: views
  name: hometasks
  download_from_repo: false
```

Leave `download_from_repo` at `false`: the view is not part of the View Assist core views, so it can only be loaded from the file you just saved.

### 3. Open it

The view is now available at `/view-assist/hometasks`:

```yaml
action: view_assist.navigate
data:
  device: sensor.viewassist_kitchen
  path: /view-assist/hometasks
```

## Choosing the list

Without further settings the view shows your first Home Tasks list. To show a specific one, add its `list_id` to the column in the view file:

```yaml
columns:
  - list_id: 01k2m4p6r8t0v2x4z6b8d0f2h4
    compact: true
```

You get the id of a list under **Developer tools → Template** with `{{ config_entry_id('todo.shopping_list') }}`.

To show different lists on the same view, use [hometasks-dynamic.yaml](https://github.com/L3t4l3s/home-tasks/blob/main/docs/view-assist/hometasks-dynamic.yaml) instead. It reads the list from the satellite's `home_tasks_list` attribute, which the "show my tasks" blueprint sets for you. Save it under the same path and file name as above.

Tips for small screens and all other options are in the [full guide](https://github.com/L3t4l3s/home-tasks/blob/main/docs/view-assist/README.md).

## Changelog

| Version | Description     |
| ------- | --------------- |
| v 1.0.0 | Initial release |
