# UIManager
_class / inherits from:Foxthorne.Singleton_

## Description
Main class referenced by the game to manage the screen.

## Properties

| Property | Description |
| --- | --- |
| `IsUIClear` | Whether there are any UI screens currently open. |

## Public Methods

| Method | Description |
| --- | --- |
| `OpenScreen` | Opens specified screen. |
| `CloseScreen` | Closes specified screen. |
| `CloseAllScreens` | Closes all open screens. |


## Messages

| Message | Description |
| --- | --- |
| `OnScreenUpdate` | Called whenever a screen update occurs. |