# Library

Part library.js file is a collection of useful reusable functions that are
not tied to any particular game state management implementation.

The other half of the file contains a [runtime](runtime.md) for building and
managing the game state and logic.

Some of these are optimized versions of common Javascript functions,
that are simpler and faster because they do less.

For example array_delete is much faster than Array.splice() because all it does
is remove an item from the array. Splice also creates a new array with the deleted items
and returns it; and since we usually don't need that it's better to use the simpler function
defined here.

Likewise, array_delete_item is faster than using array.filter because it works in-place
and doesn't need to make a copy of the array.

## Object functions

	function object_copy(original)
		Make a deep copy of an object without cycles.

## Array functions

	function new_array_iota(first, last)
		Create a new array filled with sequential integers.

	function new_array_fill(length, value)
		Create a new array and fill it with a value.
		If value is a function, it will be called for each
		element using the index as its single argument.

	function array_count(array, pred)
		Count number of items where pred(item) returns true.

	function array_delete(array, index)
		Delete the item at index.

	function array_delete_item(array, item)
		Find and delete the first instance of the item.

	function array_insert(array, index, item)
		Insert item at the index.

	function array_delete_pair(array, index)
		Delete two items at the index.

	function array_insert_pair(array, index, a, b)
		Insert two items a and b at the index.

## Set functions

Sets can be represented as a sorted array.
To use an array as a set this way, we provide these functions.

	function set_clear(set)
		Delete every entry in the set.

	function set_has(set, item)
		Check if item exists in the set.

	function set_add(set, item)
		Add an item to the set (if it doesn't alerady exist).

	function set_delete(set, item)
		Delete an item from the set (if it exists).

	function set_toggle(set, item)
		Toggle the presence of an item in the set.

	function set_difference(a, b)
		Return new set with all items in set a and not in set b.

	function set_intersect(a, b)
		Return new set with all items in set a and in set b.

## Map functions

Maps (or key/value dictionaries) can also be represented as an array of pairs
sorted on the key value.

	function map_clear(map)
		Delete every entry in the map.

	function map_has(map, key)
		Check if the map has a value associated with the key.

	function map_get(map, key, missing)
		Return the value associated with key;
		or missing if the key is not present.

	function map_set(map, key, value)
		Set the value for the key.
		
	function map_delete(map, key)
		Delete an entry.

	function map_for_each(map, fun)
		Iterate over each entry calling fun(key, value)

	function map_filter(map, pred)
		Remove entries from map where pred(key, value) returns false.

	function map_count(map, pred)
		Count number of entries where pred(key, value) returns true.

	function map_some(map, pred)
		Return true if there exists at least one entry where pred(key, value) returns true.

## Group By

The Object.groupBy function in standard Javascript is implemented here for both
Objects and our "arrays as map" representation.

	function object_group_by(items, callback)
	function map_group_by(items, callback)

## Random number generator

	function random(range)
	function shuffle(list)
