# System Call
_Should start with `System Call:`._

* Destroy
  * Syntax: `Destroy <file>`.
  * Output: None yet, will delete specified file.
* Enhance
  * Syntax: `Enhance Armament` or `Enhance Armament: Release Recollection`.
  * Output: Enhance Armament will elevate privileges via sudo.
  * Note: Requires Windows 11 24H2, or a custom sudo program in %PATH% to work right on Windows.
* Execute
  * Syntax: `Execute <any valid shell command>`
  * Output: Executes a shell command as if you had typed it at default shell.
* Generate
  * Syntax: `Generate <file>`.
  * Output: None yet, will create specified file.
* Inspect
  * Syntax: `Inspect Entire List` or `Inspect <command>`.
  * Output: Entire list is a help list, a single command will give more info on that one command. Not implemented yet.

# Cardinal
_Should start with `Cardinal::` with no space between `::` and the command. Ex: `Cardinal::Exit`._

* Exit
  * Syntax: `Exit`
  * Output: Exits the program. Alternative to a normal "exit".

# Undefined
_These don't need a modifier, should be typed as is. Ex: `help`._

* Help
  * Syntax: `Help` or `Help <command>`
  * Output: None yet, will be the same as Inspect. This is an alt version for ease of use.
* Exit
  * Syntax: `Exit`
  * Output: Exits the program. This is an alt version of `Cardinal::Exit` for ease of use.

[Updated 4/3/2025 for Alpha 0.0.2 Build 250403]