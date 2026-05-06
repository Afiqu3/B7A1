# Understanding Generics: Building Reusable Yet Strictly Typed Code

## Introduction

When writing software, one of the biggest challenges developers face is balancing **reusability** with **type safety**. You want functions and components that can work with different types of data—but you also don’t want to lose the safety and predictability that strong typing provides.

This is where **Generics** come in. Generics allow you to write flexible, reusable code while still keeping strict type checks in place. Instead of sacrificing safety for flexibility, you get both.

In this post, we’ll explore how generics work, why they matter, and how they help you build scalable and maintainable systems.

---

## What Are Generics?

Generics are a way to create components (functions, classes, interfaces) that can work with multiple data types **without losing type information**.

Think of them as placeholders for types.

Here’s a simple example in TypeScript:

```ts
function identity<T>(value: T): T {
  return value;
}
```

* `T` is a generic type parameter.
* The function takes a value of type `T` and returns the same type `T`.

Usage:

```ts
const num = identity<number>(10);   // number
const str = identity<string>("Hi"); // string
```

The key point: the type is preserved. No guessing, no `any`.

---

## Why Not Just Use `any`?

You might wonder—why not just use `any`?

```ts
function identity(value: any): any {
  return value;
}
```

This works, but it removes all type safety.

With `any`:

* You can pass anything
* You can return anything
* Type errors are not caught

With generics:

* Types are flexible **but controlled**
* Errors are caught at compile time

---

## Building Reusable Functions

Generics shine when creating reusable logic.

### Example: Array Helper

```ts
function getFirstElement<T>(arr: T[]): T {
  return arr[0];
}
```

Usage:

```ts
const firstNumber = getFirstElement([1, 2, 3]);       // number
const firstString = getFirstElement(["a", "b", "c"]); // string
```

This function works with any array type—but always returns the correct type.

---

## Generics with Multiple Types

Sometimes you need more than one type.

```ts
function pair<K, V>(key: K, value: V): [K, V] {
  return [key, value];
}
```

Usage:

```ts
const result = pair<string, number>("age", 25);
// result: [string, number]
```

This ensures both values retain their types.

---

## Generics in Interfaces

Generics are especially useful when designing reusable data structures.

```ts
interface ApiResponse<T> {
  data: T;
  success: boolean;
}
```

Usage:

```ts
const userResponse: ApiResponse<{ name: string }> = {
  data: { name: "Rahim" },
  success: true,
};
```

Now your API responses stay flexible but strongly typed.

---

## Constraints: Adding Rules to Generics

Sometimes you don’t want *any* type—you want a type with specific properties.

```ts
function getLength<T extends { length: number }>(item: T): number {
  return item.length;
}
```

Usage:

```ts
getLength("Hello");      // ✅ works
getLength([1, 2, 3]);   // ✅ works
// getLength(10);       // ❌ error
```

This ensures only compatible types are allowed.

---

## Generics in Classes

Generics also help create reusable classes.

```ts
class Box<T> {
  private value: T;

  constructor(value: T) {
    this.value = value;
  }

  getValue(): T {
    return this.value;
  }
}
```

Usage:

```ts
const numberBox = new Box<number>(100);
const stringBox = new Box<string>("Hello");
```

Each instance is strictly typed.

---

## Real-World Use Case

Imagine you’re building a medical system (like your project). You might have different data types:

* Patients
* Doctors
* Appointments

Instead of rewriting logic, you can use generics:

```ts
function fetchData<T>(url: string): Promise<T> {
  return fetch(url).then(res => res.json());
}
```

Usage:

```ts
const patients = await fetchData<Patient[]>("/api/patients");
const doctors = await fetchData<Doctor[]>("/api/doctors");
```

Same function, different data types—fully type-safe.

---

## Conclusion

Generics are one of the most powerful tools in modern programming. They let you:

* Write reusable code without duplication
* Maintain strict type safety
* Catch errors early
* Build scalable systems

Instead of choosing between flexibility and safety, generics give you both.

Once you start using them properly, you’ll notice your code becomes cleaner, more predictable, and much easier to maintain.

If you're aiming to build real-world systems—like APIs, dashboards, or even full platforms—generics are not optional. They’re essential.

---
