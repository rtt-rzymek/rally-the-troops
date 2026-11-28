# Runtime

The second half of runtime.js includes a runtime to manage the game state and logic.

There's also a simple [scripting](script.md) language that ties in with the runtime that can be used
to thread together interactive states.

## Globals

This runtime uses several global variables that are set before invoking callbacks you
define.

	var G // the global game environment
	var L // the local environment for the current game state
	var A // the role index of the currently active player(s)
	var R // the role index of the player viewing or taking the current action
	var V // the view object

## Procedures and states

The global P object contains all the game states and procedures used in the game rules.

	var P = {}

There are three types of items that can be placed in P.

### Interactive states

Interactive state objects are where the game execution pauses for user input.
In this state, you define a prompt method to generate a list of actions the user
can take. You also define action handler methods for each of these actions.

	P.foo_or_bar = {
		prompt() {
			prompt("Do you want to foo or bar?")
			button("foo")
			button("bar")
			button("pass")
		},
		foo() {
			log("Time to foo!")
			call("foo")
		},
		bar() {
			log("It's bar time!")
			call("bar")
		},
		pass() {
			end()
		},
	}

### Scripts

Script objects are a compiled list of instructions that are executed in
sequence. These scripts can invoke other procedures or game states and build
up the control flow through the game.

These objects use the syntax descripted in the [scripting](script.md) documentation.

	P.main = script(`
		for G.turn in 1 to 5 {
			call foo_or_bar
		}
	`)

### Functions

You can also put plain functions in the procedure table.
These functions must end with a transition to another state!

	P.event_apollo = function () {
		log("Apollo!")
		G.events.apollo = 1
		end()
	}

## View functions

Some functions are used in the game state prompt() callback to generate the list of actions a
player can take:

	function prompt(s)
		Set the user prompt message.

	function button(verb, enabled = true)
		Indicate that the user can click (or not) a particular action button.

	function action(verb, noun)
		Indicate that the user can interact with an object.

## Log

The game log is append-only. You must never mutate any entries, and it can only ever grow.
The one exception is in the case of undo (or some other way of rolling back state).
In this case the log must shrink only!

It is **FORBIDDEN** to change an existing entry in the log.

It is also **FORBIDDEN** to shrink AND grow the log in response to a single action.
If you need to remove entries and add them; these operations must be split across two separate actions.

> These restrictions are necessary because we only transmit the delta of the game log to the client,
> and the server side replay snapshots also depend on this behavior in order to optimize storage.

	function log(s)
		Append a line of text to the game log.

## Transitions

	function call_or_goto(pred, name, env)
	function call(name, env)
	function goto(name, env)
	function end(result)

Moving between states is done with the three basic primitives goto, call, and end.

- Goto moves to the next game state (like a tail call).

- Call jumps into another nested game state; like a function call.

- End returns to the outer game state (potentially with a return value).

When a state is a "prompt state" there are a few callbacks that are invoked on the transitions.

- `_begin` is invoked when first entering the state. It is safe to call end in here, or even to transition
to another state with call or goto.

- `_end` is invoked when exiting the state. Do **NOT** call any other state transition functions here.

- `_resume` is invoked when returning to the state from a nested call. It is safe to call end or goto or call from here.

Each state has a local environment for tracking its own data. This is accessed from the `L` variable.
You can pass arguments to a sub-state by passing an environment object to the call and goto functions.

If a value is returned from a sub-state (passed to the end function) it is available in the caller's
environment as `L.$`.

## Upvar

It's hacky, but you can access the outer state's environment with `L.L` (and the grand-parent state as `L.L.L`, etc).
This is dynamic (not lexical) scoping and can easily lead to incomprehensible spaghetti code;
but can be a very powerful tool to simplify code and re-use sub-states as well.

## The active player

The currently active player is associated with the current state.
When returning from a call, the active player is also restored to who was active before the call.
To change who is the active player in the current state call the `active()` function.

	function active(new_A)

When invoking a sub-state with call (or goto) you can set the new active player in the new state at the same time.

	function call_active(new_A, name, env)
	function goto_active(new_A, name, env)

For convenience in 2-player games you can also use the shorter invocation to set the new active player to the opponent.

	function call_opponent(name, env)
	function goto_opponent(name, env)

## Multi-active / Simultaneous acting states

It is possible to define a game state where more than one player is taking actions simultaneously.
In these states, `A` is a set of the role indexes that are active. In the prompt and action handlers
here you can tell who is viewing and taking an action with the `R` global.

There are helper functions to assist with setting up a multi-active state:

	function call_simul(name, env)
	function goto_simul(name, env)

And to "end" a multi-active state you can use end_simul which drops the R player from the list
of active players; and when there's nobody active left invokes end().

	function end_simul()

## Ending the game

To terminate a game, invoke the finish function with the role index that won the game or `"Draw"` if there was a tie.
The message is automatically added to the log and used as the prompt text for the terminated game.

	function finish(result, message)

## Undo stack

	function clear_undo()
	function push_undo()
	function pop_undo()

The global game environment holds a stack of undo points in `G.undo`.
To create an undo point, call push_undo as the first thing you do in an action handler,
before changing any game state.

Some actions should clear the undo stack; use clear_undo for this. The stack is automatically
cleared whenever the active player changes; but you will need to clear it manually when revealing
hidden information or generating random outcomes.

If you need to invoke undo from another action (for example as an alias) call the pop_undo function.

In multi-active / simultaneous game states, you should not use the built-in undo mechanism.
We don't want one player to undo what the other players are doing. For this case you'll need
to implement manual undo using button("undo") and an undo() action handler in the state object.

