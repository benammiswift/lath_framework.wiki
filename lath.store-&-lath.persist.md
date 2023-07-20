# lath.store and lath.persist

We will go through these components separately but it's important to introduce you to these together.

In short `lath.store` and `lath.persist` allow you to store lua variables inside the store table and have them persist across a scenario being saved and resumed. This means that whilst the game only preserves the state of the control values, you can now preserve the state of data in lua too.

# lath.store

`lath.store` is basically just a table in a known place but any data stored here will be handled by `lath.persist` should the game be saved and resumed.

There are some important rules for using this though due to that way in which the persist module's serialiser works.

lath.store is intended to store **strings**, **numbers** and **tables**. Other data may work but it has not been built with this in mind and as such is unsupported.
It is also crucial to note that items **must** be stored in the tables with an index, this can be a numerical index, string index or an automatically assigned index from declaring the table without index or from using `table.insert`. Table elements which are accessed via the . operator are not supported at present.

# lath.persist

`lath.persist` is the the library that drives the saving and loading of the `lath.store` data. first of all, we need to lay out some pre-requisites;

* Your train must have a control value for persist to use. the default it will use is `lathPersist`. This control value must be set up with a maximum value of `2E+09`. You can override the default control value name by assigning your name to `lath.persist.CONTROL`
* You must have some folders set up for lath to use. The path is `plugins\lath\persist` from your root Railworks directory. When releasing a product, you can simply include these empty folders as part of your package.

persist, much like update, takes control of some default Train Simulator API function. In this case they are `OnSave()` and `OnResume()`. This means you **must not** define these functions yourself. If you need to attach functionality to these functions, lath provides `lath.onSave()` and `lath.onResume()`. lath will call these functions (if defined) when their respective TS function is called, allowing you to add behaviours to these functions still.

`lath.persist` uses a small module I have written called `lath.ltn` or Lua Table Notation. This is kind of a play on JSON, basically the `lath.store` is serialised out into valid Lua code, this is then loaded and parsed by Lua itself. This seriously lightens the requirements for the ltn library by essentially making it that only a serialiser is needed as the file parsing exists within the language.