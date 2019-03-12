This is a collection of useful tips I've learned from programming this atrocity

***

- Make sure you factory default all CAN ESCs every time you initialize them, otherwise old settings may screw stuff up.
- Notifiers and default commands don't mix. Try to use `execute()` if at all possible.
- Jevois USB ports don't like movement. Prefer locking connectors like ethernet for field use.
- DON'T ZERO MECHANISMS IN TELEOPINIT
