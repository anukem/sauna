Sauna is a full stack framework written in Rust that borrows ideas from the elm architecture.

You have a model, which represents the entire state of your app. That state gets updated with structured messages. From your model, you have a pure function to a view. Views can be composed together from smaller pieces of the model.

Rust is a great choice for an architecture like this because we can enforce the structure of messages with ADT's.

In fact, the entire model can be an ADT.

The views can be pure functions over the model.

We can write tests for the views against the model.

We can track state transistions with each update to the model.

Because Rust can compile to WASM, we also get certain performance and sandbox benefits too.
