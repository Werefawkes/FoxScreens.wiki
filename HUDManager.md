# HUDManager
_class / Inherits from:Foxthorne.Singleton / Implemented in:Foxthorne.UIManager_

## Description
Main class referenced by the game to manage the heads-up-display.

## Properties

| Property | Description |
| --- | --- |
| IsHUDClear | Whether there are any screens currently open in the HUD. |

## Public Methods

| Method | Description |
| --- | --- |
| OpenScreen | Opens specified screen. |
| CloseScreen | Closes specified screen. |
| CloseAllScreens | Closes all open screens. |


## Messages

| Message | Description |
| --- | --- |
| OnScreenUpdate | Called whenever a screen update occurs. |