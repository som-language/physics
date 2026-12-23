# physics

Physics behind one interface, `World`: `JoltWorld` is Jolt Physics, and `FakeWorld` a flat floor for tests.

A package for [som](https://github.com/Somfic/som). Name it in your `@package.som`:

```som
Package { name: "game", uses: [git("github.com/som-language/physics", "main")] }
```

Then `use physics`. The doc at the top of `physics.som` has an example.
