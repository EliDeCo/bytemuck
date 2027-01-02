# Making your own struct `Zeroable`

This works for a struct if every field's type is in the [field table](#field-table). Enums, unions, `repr(packed)` and
`repr(align(N))` aren't supported.

The example is a struct `Player<T>` in a crate called `game`. Lines marked `EDIT` are the ones that depend on your
struct.

## 1. `maraca.toml`

```toml
[dependencies]
bytemuck = { path = "../bytemuck" }

[policy]
allow_foreign = ["bytemuck"]
```

## 2. `src/lib.rt`

```rust
use bytemuck::{ZeroBytes, Zeroable};
ghost { use Rattle.bytemuck.specs as bytemuck };

#[derive(Drop)]
#[repr(C)]
pub struct Player<T> {
  pub id: u64,
  pub score: T,
}

impl<T: Zeroable> Zeroable for Player<T> {
  ghost always_returns = { bytemuck.always_if T-Zeroable.always_returns }; // EDIT: see "Type parameters"
}
impl<T: Zeroable> ZeroBytes for Player<T> {
  ghost zero = { record { id = 0; score = T-ZeroBytes.zero } }; // EDIT: `name = zero` for each field
  ghost model = { bytemuck.variant 0 [ bytemuck.number 0, T-ZeroBytes.model ] }; // EDIT: a model for each field
  #[total]
  fn zeros_are_valid() {
    core::mem::size_of::<Self>();
    u64::zeros_are_valid(); // EDIT: a call for each field, in order, even if two have the same type
    T::zeros_are_valid();
  }
}
```

Keep `#[repr(C)]`. Without it the compiler may reorder the fields, and then the proof fails.

Look up each field's zero, model and call in the [field table](#field-table). In a tuple struct, the fields are named
`field-0`, `field-1` and so on.

**Type parameters**

| Your impl | `always_returns` |
|---|---|
| `impl Zeroable for S` | `bytemuck.always` |
| `impl<T: Zeroable> Zeroable for S<T>` | `bytemuck.always_if T-Zeroable.always_returns` |
| `impl<T: ZeroableInOption> Zeroable for S<T>` | `bytemuck.always_if T-ZeroableInOption.always_returns` |
| `impl<A: Zeroable, B: Zeroable> Zeroable for S<A, B>` | `bytemuck.always_and A-Zeroable.always_returns (bytemuck.always_if B-Zeroable.always_returns)` |

For three, it's `always_and A… (bytemuck.always_and B… (bytemuck.always_if C…))`, and so on. Skip any `const N: usize`, and
any parameter with neither bound.

**Lifetimes**

They don't change `always_returns`. In the proof files, `'a` is `g.lifetime-a`, and lifetimes come before the type
parameters: for `Player<'a, T>`, write `MY_CRATE.Player-source S.declarations g.lifetime-a g.T`. A struct with a lifetime
but no type parameters follows the "if no type parameters" edits.

## 3. Get your names

Run `maraca build`. It fails, and the error starts with the name you need:

```text
error: `impl-ZeroBytes-for-Player-T-zeros_are_valid` has goals that proofs/ doesn't answer
```

Paste the two files below, then find and replace these three words in both:

| Replace | With | Here |
|---|---|---|
| `MY_GOAL` | The name from the error | `impl-ZeroBytes-for-Player-T-zeros_are_valid` |
| `MY_STRUCT` | Your struct. If it's in a module, put that in front: `shapes-Player` | `Player` |
| `MY_CRATE` | Your crate's name | `game` |

Then go through the `EDIT` lines.

## 4. `proofs/Invariants.antt`

```text
from RattleGenerated.Prelude use None, ThisTarget, ⊤
mod invariants {𝓁} ⦃this_target : ThisTarget⦄ where
from Rattle.bytemuck.specs.Lemmas {𝓁} use
    ZeroField, a_bool, a_cell, a_char, a_f32, a_f64, a_i128, a_i16, a_i32, a_i64, a_i8, a_isize, a_manually_drop,
    a_maybe_uninit, a_phantom_data, a_phantom_pinned, a_pointer, a_reverse, a_saturating, a_simd, a_struct, a_tuple,
    a_u128, a_u16, a_u32, a_u64, a_u8, a_unit, a_usize, a_wrapping, an_array, an_atomic, an_option, an_unsafe_cell,
    extern_fn_to, field, first_promises, fn_to, mut_slice_of, mut_to, non_null_to, non_zero_i128, non_zero_i16,
    non_zero_i32, non_zero_i64, non_zero_i8, non_zero_isize, non_zero_u128, non_zero_u16, non_zero_u32, non_zero_u64,
    non_zero_u8, non_zero_usize, ref_slice_of, ref_str, ref_to
use Rattle.MY_CRATE.contracts {𝓁} as MY_CRATE
use Rattle.MY_CRATE.crate.given {𝓁} as given
from RattleChecker.Starred {𝓁} use RestAfterCall
from RattleLanguage.Types use Declarations
from std.List use List, [], ◌∷◌

-- ======== MY_STRUCT ========

abbrev pub MY_STRUCT-fields : ⦃D : Declarations⦄ → MY_CRATE.MY_GOAL-contract.Generics → List ZeroField
MY_STRUCT-fields ⦃D = D⦄ g = [
  a_u64,                                           -- EDIT: a list entry for each field, in order
  field g.T g.T-ZeroBytes.model g.T-ZeroBytes.zero
]

abbrev pub MY_GOAL : (g : _) → given.MY_GOAL-given g   -- EDIT if no type parameters: given.MY_GOAL-given
MY_GOAL _ = record {                                   -- EDIT if no type parameters: MY_GOAL = record {
  zeros_are_valid*-ensures = λ _. ⊤;                   -- EDIT: a line for each field
  zeros_are_valid-2*-ensures = λ _. ⊤;
  returns*-requires = λ _. ⊤;
}

-- Field 1
abbrev pub MY_GOAL-zeros_are_valid*-rest : ⦃D : Declarations⦄ → RestAfterCall MY_CRATE.MY_GOAL-contract
MY_GOAL-zeros_are_valid*-rest g _ _ = first_promises 1 (MY_STRUCT-fields g)

-- Field 2. EDIT: a copy of this for each field after the first
abbrev pub MY_GOAL-zeros_are_valid-2*-rest : ⦃D : Declarations⦄ → RestAfterCall MY_CRATE.MY_GOAL-contract
MY_GOAL-zeros_are_valid-2*-rest g _ _ = first_promises 2 (MY_STRUCT-fields g)
```

## 5. `proofs/Lib.antt`

```text
from RattleGenerated.Prelude use ThisTarget
mod proofs {𝓁} ⦃this_target : ThisTarget⦄ where
use Rattle.MY_CRATE.contracts {𝓁} as MY_CRATE
use Rattle.MY_CRATE.crate.invariants {𝓁} as invariants
use Rattle.MY_CRATE.crate.needs {𝓁} as needs
from Rattle.bytemuck.specs.Lemmas {𝓁} use making_promise, next_promise, struct_returns
from Rattle.bytemuck.specs.Lifetimes {𝓁} use
    [], array_at, cell_at, manually_drop_at, maybe_uninit_at, next_as, next_at, option_at, phantom_data_at, ref_at,
    reverse_at, saturating_at, slice_at, stays, str_at, struct_at, tuple_at, unsafe_cell_at, wrapping_at, ◌∷◌
from RattleAssertions.Assertion {𝓁} use Resources
from RattleGenerated.Logic.Types.Forms {𝓁} use no_layout
from RattleOwnership.Builtin {𝓁} use HasBuiltins
from RattleOwnership.Setting {𝓁} use Setting, the_declarations
from RattleSpecs.Proofs.SepScript {𝓁} use entailed
from RattleTyping.Entry {𝓁} use Entry
from std.List use [], ◌∷◌
from std.Path use refl

pub from Rattle.core.specs.Lemmas.Auto use auto as default_tactic

mod _ ⦃R : Resources⦄ ⦃S : Setting⦄ ⦃B : HasBuiltins⦄ where
  -- ======== MY_STRUCT ========

  -- Field 1
  pub MY_GOAL-zeros_are_valid* : (e : Entry needs.MY_GOAL-subject) → needs.MY_GOAL-zeros_are_valid*-goal e
  MY_GOAL-zeros_are_valid* e _ _ _ _ _ _ =
      next_promise (invariants.MY_STRUCT-fields e.generics) 0 refl λ _ _ _. (tt, tt)

  -- Field 2. EDIT: a copy of this for each field after the first
  pub MY_GOAL-zeros_are_valid-2* : (e : Entry needs.MY_GOAL-subject) → needs.MY_GOAL-zeros_are_valid-2*-goal e
  MY_GOAL-zeros_are_valid-2* e _ _ _ _ _ _ =
      next_promise (invariants.MY_STRUCT-fields e.generics) 1 refl λ _ _ _. (tt, tt)

  pub MY_GOAL-returns* : (e : Entry needs.MY_GOAL-subject) → needs.MY_GOAL-returns*-goal e
  MY_GOAL-returns* e _ _ =
      let g = e.generics in
      record {
        same_locals = refl;
        steps = entailed (making_promise (λ _. (refl, tt)) (struct_returns e
          (MY_CRATE.MY_STRUCT-source S.declarations g.T)  -- EDIT: `g.` and its name for each type parameter
          (MY_CRATE.MY_STRUCT-type no_layout) (invariants.MY_STRUCT-fields g)
          refl refl refl refl (λ _ _. tt) λ _ same i.
          record { id = same.0 i; score = same.1.0 i }    -- EDIT: your field names
        ));
      }
```

**Numbers for each field**

| Field | Name | In `Invariants.antt` | In `Lib.antt` | In the last `record` |
|---|---|---|---|---|
| 1st | `zeros_are_valid*` | `first_promises 1` | `next_promise (…) 0` | `same.0 i` |
| 2nd | `zeros_are_valid-2*` | `first_promises 2` | `next_promise (…) 1` | `same.1.0 i` |
| 3rd | `zeros_are_valid-3*` | `first_promises 3` | `next_promise (…) 2` | `same.1.1.0 i` |

If a field has a lifetime in its type, see [Fields with a lifetime](#fields-with-a-lifetime) for what replaces its
`next_promise` line.

With only one field, delete the `Field 2` parts and the `zeros_are_valid-2*-ensures` line. With none, delete the `Field 1`
parts and the `zeros_are_valid*-ensures` line too, use `[]` for the list (and in `model`), and `record {}` for the zero and
the last `record`.

Run `maraca build` again. When it passes, you're done: `Player::<u64>::zeroed()` works.

**More structs in the same crate:** keep one copy of the lines above `======== MY_STRUCT ========` in each file, and paste
the part from there on once for each struct.

## Fields with a lifetime

This is for a field such as `Option<&'a T>` or `[Option<&'a T>; 4]`. In `Lib.antt`, use these lines in place of its
`next_promise` line:

```text
      next_at (invariants.MY_STRUCT-fields (record e.generics { lifetime-a = _ }))  -- EDIT: each lifetime in this field
        (invariants.MY_STRUCT-fields e.generics) 0                                  -- EDIT: the field's number, as above
        (array_at e (option_at e (ref_at refl) refl) refl)                          -- EDIT: the rule for the field's type
        refl λ _ _ _. (tt, tt)
```

For two lifetimes, write `{ lifetime-a = _; lifetime-b = _ }`. Build the rule from this table, from the outside in, where
`F-rule` is the rule for `F`. The one above is for `[Option<&'a T>; 4]`.

| Type | Rule |
|---|---|
| Anything without a lifetime, such as `u64` or `T` | `stays` |
| `&'a T`, `&'a mut T`, `fn(&'a T)` | `(ref_at refl)` |
| `&'a [T]`, `&'a mut [T]`, `extern "C" fn(&'a T)` | `(slice_at e refl)` |
| `&'a str` | `(str_at e refl)` |
| `Option<F>` | `(option_at e F-rule refl)` |
| `[F; N]` | `(array_at e F-rule refl)` |
| `(F, G)`, and so on up to 8 | `(tuple_at e [ F-rule, G-rule ] refl)` |
| `Wrapping<F>` | `(wrapping_at e F-rule refl)` |
| `Saturating<F>` | `(saturating_at e F-rule refl)` |
| `Reverse<F>` | `(reverse_at e F-rule refl)` |
| `ManuallyDrop<F>` | `(manually_drop_at e F-rule refl)` |
| `UnsafeCell<F>` | `(unsafe_cell_at e F-rule refl)` |
| `Cell<F>` | `(cell_at e F-rule refl)` |
| `MaybeUninit<F>` | `(maybe_uninit_at e F-rule refl)` |
| `PhantomData<F>` | `(phantom_data_at e refl)` |
| `Inner<'a, T>` (your own) | `(struct_at e (MY_CRATE.Inner-type no_layout) [ [ F-rule, G-rule ] ] refl λ _ _. tt)`, with a rule for each of its fields |

- A lifetime behind a raw pointer or a `NonNull` doesn't count. `Option<NonNull<&'a T>>` keeps `next_promise`, and its rule
  is `stays`.
- For a `Cell`, also add `core::mem::size_of::<UnsafeCell<()>>();` to `zeros_are_valid`, under the line with
  `size_of::<Self>()`, and import `core::cell::UnsafeCell`.
- `'static` is `[]` in a list entry, as in `an_option (ref_to [] a_u64.type)`. Keep `next_promise` for it, unless your struct
  has a lifetime of its own. Then use `next_as` with the field's list entry, where every lifetime is `_` and `g` is
  `e.generics`, and import what the entry uses from `Rattle.bytemuck.specs.Lemmas`:

  ```text
      next_as (an_option (ref_to _ a_u64.type)) (invariants.MY_STRUCT-fields e.generics) 0
        (option_at e (ref_at refl) refl)
        refl λ _ _ _. (tt, tt)
  ```

## Field table

`F` is the type inside. Where you see `F-zero`, `F-model` or `F-entry`, put what this table gives for `F`, in parentheses if
it has spaces.

| Field type | Call | Zero | Model | List entry |
|---|---|---|---|---|
| `u8`, `u16`, `u32`, `u64`, `u128`, `usize` | `u64::zeros_are_valid()` | `0` | `bytemuck.number 0` | `a_u64` |
| `i8`, `i16`, `i32`, `i64`, `i128`, `isize` | `i64::zeros_are_valid()` | `bytemuck.signed_zero` | `bytemuck.number 0` | `a_i64` |
| `f32` | `f32::zeros_are_valid()` | `bytemuck.f32_zero` | `bytemuck.number 0` | `a_f32` |
| `f64` | `f64::zeros_are_valid()` | `bytemuck.f64_zero` | `bytemuck.number 0` | `a_f64` |
| `bool` | `bool::zeros_are_valid()` | `false` | `bytemuck.number 0` | `a_bool` |
| `char` | `char::zeros_are_valid()` | `0` | `bytemuck.number 0` | `a_char` |
| `()` | `<()>::zeros_are_valid()` | `tt` | `bytemuck.number 0` | `a_unit` |
| `T` (your type parameter) | `T::zeros_are_valid()` | `T-ZeroBytes.zero` | `T-ZeroBytes.model` | `field g.T g.T-ZeroBytes.model g.T-ZeroBytes.zero` |
| `[F; 4]` | `<[F; 4]>::zeros_are_valid()` | `bytemuck.replicate 4 F-zero` | `bytemuck.listed (bytemuck.replicate 4 F-model)` | `an_array F-entry 4` |
| `[F; N]` (your `const N`) | `<[F; N]>::zeros_are_valid()` | `bytemuck.replicate N F-zero` | `bytemuck.listed (bytemuck.replicate N F-model)` | `an_array F-entry g.N` |
| `(F,)` | `<(F,)>::zeros_are_valid()` | `F-zero` | `bytemuck.variant 0 [ F-model ]` | `a_tuple [ F-entry ]` |
| `(F, G)`, and so on up to 8 | `<(F, G)>::zeros_are_valid()` | `(F-zero, G-zero)` | `bytemuck.variant 0 [ F-model, G-model ]` | `a_tuple [ F-entry, G-entry ]` |
| `Wrapping<F>` | `Wrapping::<F>::zeros_are_valid()` | `record { field-0 = F-zero }` | `bytemuck.variant 0 [ F-model ]` | `a_wrapping F-entry` |
| `Saturating<F>` | `Saturating::<F>::zeros_are_valid()` | `record { field-0 = F-zero }` | `bytemuck.variant 0 [ F-model ]` | `a_saturating F-entry` |
| `Reverse<F>` | `Reverse::<F>::zeros_are_valid()` | `record { field-0 = F-zero }` | `bytemuck.variant 0 [ F-model ]` | `a_reverse F-entry` |
| `ManuallyDrop<F>` | `ManuallyDrop::<F>::zeros_are_valid()` | `record { value = F-zero }` | `bytemuck.variant 0 [ F-model ]` | `a_manually_drop F-entry` |
| `UnsafeCell<F>` | `UnsafeCell::<F>::zeros_are_valid()` | `F-zero` | `F-model` | `an_unsafe_cell F-entry` |
| `Cell<F>` | `Cell::<F>::zeros_are_valid()` | `tt` | `bytemuck.number 0` | `a_cell F-entry` |
| `AtomicU64`, and every other atomic integer | `AtomicU64::zeros_are_valid()` | `tt` | `bytemuck.number 0` | `an_atomic a_u64` |
| `AtomicBool` | `AtomicBool::zeros_are_valid()` | `tt` | `bytemuck.number 0` | `an_atomic a_bool` |
| `AtomicPtr<T>` (any `T`) | `AtomicPtr::<T>::zeros_are_valid()` | `tt` | `bytemuck.number 0` | `an_atomic a_pointer` |
| `Simd<F, 4>` | `Simd::<F, 4>::zeros_are_valid()` | `bytemuck.replicate 4 F-zero` | `bytemuck.listed (bytemuck.replicate 4 F-model)` | `a_simd F-entry 4` |
| `Simd<F, N>` (your `const N`) | `Simd::<F, N>::zeros_are_valid()` | `bytemuck.replicate N F-zero` | `bytemuck.listed (bytemuck.replicate N F-model)` | `a_simd F-entry g.N` |
| `*const T` (any `T`) | `<*const T>::zeros_are_valid()` | `bytemuck.null` | `bytemuck.pointer_model bytemuck.null` | `a_pointer` |
| `*mut T` (any `T`) | `<*mut T>::zeros_are_valid()` | `bytemuck.null` | `bytemuck.pointer_model bytemuck.null` | `a_pointer` |
| `Option<NonZeroU64>`, and every other `NonZero` integer | `Option::<NonZeroU64>::zeros_are_valid()` | `None` | `bytemuck.variant 0 []` | `an_option non_zero_u64` |
| `Option<T>` (your `T: ZeroableInOption`) | `Option::<T>::zeros_are_valid()` | `None` | `bytemuck.variant 0 []` | `an_option g.T` |
| `Option<NonNull<T>>` | `Option::<NonNull<T>>::zeros_are_valid()` | `None` | `bytemuck.variant 0 []` | `an_option (non_null_to g.T)` |
| `Option<&'a T>` | `Option::<&'a T>::zeros_are_valid()` | `None` | `bytemuck.variant 0 []` | `an_option (ref_to g.lifetime-a g.T)` |
| `Option<&'a mut T>` | `Option::<&'a mut T>::zeros_are_valid()` | `None` | `bytemuck.variant 0 []` | `an_option (mut_to g.lifetime-a g.T)` |
| `Option<&'a [T]>` | `Option::<&'a [T]>::zeros_are_valid()` | `None` | `bytemuck.variant 0 []` | `an_option (ref_slice_of g.lifetime-a g.T)` |
| `Option<&'a mut [T]>` | `Option::<&'a mut [T]>::zeros_are_valid()` | `None` | `bytemuck.variant 0 []` | `an_option (mut_slice_of g.lifetime-a g.T)` |
| `Option<&'a str>` | `Option::<&'a str>::zeros_are_valid()` | `None` | `bytemuck.variant 0 []` | `an_option (ref_str g.lifetime-a)` |
| `Option<fn(T, u8) -> u32>` | `Option::<fn(T, u8) -> u32>::zeros_are_valid()` | `None` | `bytemuck.variant 0 []` | `an_option (fn_to [ g.T, a_u8.type ] a_u32.type)` |
| `Option<extern "C" fn(T, u8) -> u32>` | `Option::<extern "C" fn(T, u8) -> u32>::zeros_are_valid()` | `None` | `bytemuck.variant 0 []` | `an_option (extern_fn_to [ g.T, a_u8.type ] a_u32.type)` |
| `PhantomData<T>` (your type parameter) | `PhantomData::<T>::zeros_are_valid()` | `record {}` | `bytemuck.variant 0 []` | `a_phantom_data g.T` |
| `PhantomData<F>` | `PhantomData::<F>::zeros_are_valid()` | `record {}` | `bytemuck.variant 0 []` | `a_phantom_data F-entry.type` |
| `PhantomData<Tag>` (`Tag` is your own) | `PhantomData::<Tag>::zeros_are_valid()` | `record {}` | `bytemuck.variant 0 []` | `a_phantom_data (MY_CRATE.Tag-source D)` |
| `PhantomPinned` | `PhantomPinned::zeros_are_valid()` | `record {}` | `bytemuck.variant 0 []` | `a_phantom_pinned` |
| `MaybeUninit<T>` | `MaybeUninit::<T>::zeros_are_valid()` | `None` | `bytemuck.number 0` | `a_maybe_uninit g.T` |
| `MaybeUninit<F>` | `MaybeUninit::<F>::zeros_are_valid()` | `None` | `bytemuck.number 0` | `a_maybe_uninit F-entry.type` |
| `Player<F>` (your own) | `Player::<F>::zeros_are_valid()` | `record { id = 0; score = F-zero }` | `bytemuck.variant 0 [ bytemuck.number 0, F-model ]` | `a_struct (MY_CRATE.Player-source D F-entry.type) [ a_u64, F-entry ] (record { id = 0; score = F-zero })` |
| `Pos` (your own, no parameters) | `Pos::zeros_are_valid()` | `record { x = 0; y = 0 }` | `bytemuck.variant 0 [ bytemuck.number 0, bytemuck.number 0 ]` | `a_struct (MY_CRATE.Pos-source D) [ a_u64, a_u64 ] (record { x = 0; y = 0 })` |

- For another number, change `u64` or `i64` to its name in the call and the list entry: `u8::zeros_are_valid()` and `a_u8`,
  `AtomicU8::zeros_are_valid()` and `an_atomic a_u8`, or `Option::<NonZeroU8>::zeros_are_valid()` and
  `an_option non_zero_u8`.
- In a list entry, write `g.T-ZeroBytes.zero` where the Rust file says `T-ZeroBytes.zero`.
- A field with a lifetime also needs [other lines](#fields-with-a-lifetime) in `Lib.antt`.
- For a `PhantomData` or `MaybeUninit` of a plain reference, use what the reference has inside `an_option`:
  `a_phantom_data (ref_to g.lifetime-a g.T)`.
- To make a struct that points to itself, use `Option<NonNull<Self>>`. `Option<&'a Self>` doesn't work.
- For a function pointer, list the argument types and then the result, which is `a_unit.type` if there is none:
  `fn_to [] a_unit.type` for `fn()`. An `unsafe` one has the same list entry. It can have up to 13 arguments, and a
  reference in it needs a named lifetime: `fn(&'a T)` works, but `fn(&T)` doesn't.
- For `NonNull<F>` or `&'a F`, where `F` isn't your type parameter, write `F-entry.type` in place of `g.T`. For your own
  struct, write `(MY_CRATE.Player-source D g.T)`.
- In a `Simd`, `F` can be any number except `isize`, `u128` and `i128`, which Rattle doesn't allow as lanes. For `Simd<F, N>`,
  your struct and both impls also need `where LaneCount<N>: SupportedLaneCount`.
- Your own struct has to be `Zeroable` itself first. Its zero and model are the ones you gave it, and `a_struct` takes its
  `-source`, its list, and its zero. If it's in a module, write `MY_CRATE.shapes-Player-source`.
  If it has a lifetime, that comes first: `MY_CRATE.Player-source D g.lifetime-a g.T`.
