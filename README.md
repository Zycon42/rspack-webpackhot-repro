# rspack `import.meta.webpackHot?.` miscompile repro

Minimal reproduction: when HMR is disabled, rspack compiles

```js
import.meta.webpackHot?.dispose(() => console.log('bye'));
```

to

```js
undefined(() => console.log('bye'));
```

replacing the callee with `undefined` but keeping the call - a `TypeError`
at module evaluation time that prevents the rest of the module from running.

## Reproduce

```
npm install
npm test
```

`npm test` builds and runs `dist/main.js`, which throws:

```
undefined(() => console.log('bye'));
^
TypeError: undefined is not a function
```

`hello` is never printed.

## Expected

What webpack 5.108.3 emits for the identical input/config - the optional
call short-circuits away and the module keeps running:

```js
 undefined;
console.log('hello');
```

## Notes

- Reproduced on rspack 2.1.2 (latest), 2.0.6, and 1.7.12 - both major versions.
- Not specific to `webpackHot`: any `import.meta.<member>?.method(...)` miscompiles the same way.
- Not specific to production: `mode: 'development'` without `HotModuleReplacementPlugin` emits the same `undefined(...)`.
- With `minimize: true` the broken call survives as `(void 0)(...)`.
- The statement-guard form compiles away cleanly and is the workaround:

  ```js
  if (import.meta.webpackHot) {
    import.meta.webpackHot.dispose(() => console.log('bye'));
  }
  ```
