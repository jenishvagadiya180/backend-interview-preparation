# 24. How do you implement circular dependencies?

A circular dependency occurs when module A imports module B and module B imports module A, directly or indirectly. CommonJS caches modules during loading and may return partially initialized exports when a cycle is encountered. This can produce undefined values or errors if code accesses exports too early. ES Modules support circular imports through live bindings, but reading an uninitialized binding can cause a ReferenceError. Although possible, circular dependencies should usually be avoided. Move shared functionality to a third module, use dependency injection or introduce a coordinating service. This makes initialization predictable and dependencies easier to test.

## Example

Example: instead of `userService ↔ orderService`, let `checkoutService` depend on both and move shared types into `types.ts`.
