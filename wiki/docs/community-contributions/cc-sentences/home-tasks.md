---
title: Home Tasks
---

Three blueprints that connect [Home Tasks](https://github.com/L3t4l3s/home-tasks) lists with your satellites:

1. **Show my tasks**: ask for your tasks, the satellite tells you what is open and shows the list
2. **Add a task by voice**: including person, priority, due date and time, all in one sentence
3. **Reminders**: reminders and overdue tasks are announced and shown on your satellites

This is a community contribution authored by user [L3t4l3s (Github)](https://github.com/L3t4l3s). Support can be obtained through the [Home Tasks issues](https://github.com/L3t4l3s/home-tasks/issues) on Github.

## Prerequisites

- View Assist integration and dashboard
- The [Home Tasks](https://github.com/L3t4l3s/home-tasks#installation) integration, version 2.5.0 or newer, with at least one list. Install it from the Home Assistant Marketplace, or from HACS on Home Assistant versions before 2026.11
- The [Home Tasks view](../cc-views/home-tasks.md), which the blueprints open on the satellite
- For the reminders blueprint: Home Assistant 2025.4 or newer, and satellites that support announcements

## Show my tasks

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FL3t4l3s%2Fhome-tasks%2Fblob%2Fmain%2Fdocs%2Fview-assist%2Fblueprint-hometasks.yaml)

| Sample command | Sample response |
| -------------- | --------------- |
| "Show me my task list" | "There are 4 open tasks on your Household. The next ones are Take out the bins, Water the plants, ..." |
| "What do I have to do today" | "There is nothing open on your Household" |

The sentences, the responses and the number of tasks read out can be changed in the blueprint.

## Add a task by voice

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FL3t4l3s%2Fhome-tasks%2Fblob%2Fmain%2Fdocs%2Fview-assist%2Fblueprint-hometasks-add.yaml)

| Sample command | Result |
| -------------- | ------ |
| "Add task water the plants" | *Water the plants* |
| "Add task pay the bill for Anna with high priority due Friday at 5 pm" | *Pay the bill*, assigned to Anna, high priority, due Friday at 17:00 |

Person, priority, date and time are read from the end of the sentence, in any order. Whatever is not recognized stays in the title. English and German are built in; the inputs for German are listed in the [full guide](https://github.com/L3t4l3s/home-tasks/blob/main/docs/view-assist/README.md#4-add-tasks-by-voice-optional).

If you turn on **Show the list on View Assist**, the satellite also opens the Home Tasks view afterwards.

## Reminders on your satellites

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FL3t4l3s%2Fhome-tasks%2Fblob%2Fmain%2Fdocs%2Fview-assist%2Fblueprint-hometasks-reminders.yaml)

When a Home Tasks reminder fires or a task is overdue (optionally also when it is due today), the satellite

- announces it,
- opens the Home Tasks view for a while,
- shows an icon in the status bar until the task is done.

Each of the three can be turned off. You choose the satellites as in the [Device Alerts](../../extend-functionality/sentences/device-alerts.md) blueprint: all of them, specific ones, or a template, for example by the person the task is assigned to. Satellites in do not disturb mode are not spoken to, and you can set the hours in which announcements are allowed.

## Changelog

| Version | Description     |
| ------- | --------------- |
| v 1.0.0 | Initial release |
