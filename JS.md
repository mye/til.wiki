
[A Node, TypeScript, TS-Node and ESM experience that works](https://news.ycombinator.com/item?id=38361053)

[Pure ESM package](https://gist.github.com/sindresorhus/a39789f98801d908bbc7ff3ecc99d99c#how-can-i-make-my-typescript-project-output-esm)


```typescript
type A = [number, string]
type B = [boolean, number]

const a: [number, string] = [42, "hello world"]
const b: [boolean, number] = [false, 0]

function foo<Ta extends [...any[]], Tb extends [...any[]]>(a: Ta, b: Tb): [...Ta, ...Tb] {
  return [...a, ...b]
}

const c = foo(a, b)
console.log(c)
```