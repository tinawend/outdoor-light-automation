# Outdoor Light Automation

This project automates a Tuya outdoor smartplug connected to Home Assistant.

## Overview

The goal is to automatically turn the outdoor light on and off at specific times.

## Setup

1.  Open your Home Assistant configuration directory.
2.  Open (or create) `automations.yaml`.
3.  Copy the content of `automation.yaml` from this project and paste it into your `automations.yaml` file.
4.  Reload Automations in Home Assistant (Developer Tools > YAML > Automations).

## Configuration

- **Entity**: `switch.sh_op01_outdoor_smart_plug_wb_uttag_1`
- **Schedule** (Local Time):
    - ON: 15:00
    - OFF: 09:00

