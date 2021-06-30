The key differences from the default stencil init and what you need to make `mode` work:
* [`src/global/global.ts`](https://github.com/ghingis/stencil-style-mode/blob/main/src/global/global.ts)
* the [config](https://github.com/ghingis/stencil-style-mode/blob/main/stencil.config.ts#L5) in `stencil.config.ts` that registers it
```ts
  globalScript: './src/global/global.ts',
```
* the components specific styles [in the `Componet` decorator](https://github.com/ghingis/stencil-style-mode/blob/main/src/components/my-component/my-component.tsx#L6-L9)
```ts
  styleUrls: {
    ios: 'my-component-ios.css',
    md: 'my-component-md.css',
  },
```

>Note: The decorators in your components have to have a non-empty `styleUrls` in order to `getMode()` return with the proper value.