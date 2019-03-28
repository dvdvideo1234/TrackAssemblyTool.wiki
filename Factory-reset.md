### Dude I've messed up my console variables, how can I factory reset them?
Easy. First, you need to enable the developer mode via `trackassembly_devmode 1`
Then in the bodyguard/skin text box ( or `trackassembly_bgskids` variable ) type:
* `reset convars`
  Resets all convars to the factory default settings
* `delete`
  Followed by a space for deleting a bunch exported databases without quitting
  the game, followed by the `prefixes` you want to delete, separated by space,
  You can delete multiple prefixes at once. For client use `cl_` and server `sv_`.
  **You cannot delete the prefixes when you are connected to a remote server due to security reasons**

Press enter to apply an option from these above and click the `Reset variables` button.

*Note: The console variables being set in this question will be reset also*