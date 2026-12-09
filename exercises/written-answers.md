# Written exercise answers

Answers to the design exercises that have no automated test. The UML diagrams
themselves are in
[`plantuml/exercises/vehicles-uml-starter.puml`](../plantuml/exercises/vehicles-uml-starter.puml)
and
[`plantuml/exercises/library-uml-starter.puml`](../plantuml/exercises/library-uml-starter.puml).

---

## Chapter 3, Question 2: from Java to UML

Completed in `vehicles-uml-starter.puml`:

- `Vehicle` is an **abstract class** with a protected field `# make : String`, a
  constructor, and an **abstract** method `+ {abstract} maxSpeed() : int`.
- `Car` extends `Vehicle`: solid line with a hollow triangle, `Vehicle <|-- Car`.
- `ElectricCar` extends `Car` (`Car <|-- ElectricCar`), has the private field
  `- batteryLevel : int`, and overrides `maxSpeed()`.
- `ElectricCar` implements `Chargeable`: dashed line with a hollow triangle,
  `Chargeable <|.. ElectricCar`. It also lists `+ charge() : void`.

---

## Chapter 8, Question 1: noun–verb analysis and UML

### 1. Nouns → candidate classes

| Noun | Decision | Reason |
|---|---|---|
| library | **Catalogue** (renamed) | The system as a whole. What we actually model is the collection of items, so the class is `Catalogue`. |
| member | **Member** (class) | An actor with state: member number, loans, holds, late fee. |
| item | **Item** (abstract class) | Common supertype: title + catalogue number. |
| title | rejected → attribute | A simple value of `Item`. |
| catalogue number | rejected → attribute | A unique identifier of `Item` (also the key in `Catalogue`). |
| book | rejected as a subclass → `ItemType.BOOK` | Differs from a DVD **only** in loan period, which is data rather than behaviour. |
| DVD | rejected as a subclass → `ItemType.DVD` | Same reason as book. |
| three weeks / one week | rejected → attribute value | The value of `loanPeriodDays` (21 / 7). |
| reference-only item | **ReferenceItem** (class) | Supports *fewer operations*: it cannot be borrowed. That is a behavioural difference. |
| member number | rejected → attribute | `id` on `LibraryUser`. |
| hold | **Hold** (class) | Has its own data (who, which item, when) and lifetime. |
| loan ("on loan") | **Loan** (class) | Needed to know who has an item and when it's due, and later to compute late fees. |
| librarian | **Librarian** (class) | An actor with different responsibilities from a member. |
| catalogue | **Catalogue** (class) | Where new items are added; lets us look items up by number. |
| late fee | rejected → attribute | A number on `Member`. |

### 2. Verbs → responsibilities

| Verb phrase | Responsible class | Collaborators |
|---|---|---|
| borrow items | `BorrowableItem.borrow(member)` (via `Borrowable`) | `Member`, `Loan` |
| log in with a member number | `LibraryUser.logIn(id)` | — |
| place a hold on an item that is on loan | `BorrowableItem.placeHold(member)`; `Member.placeHold(item)` delegates to it | `Hold`, `Loan` (to check on-loan status) |
| add new items to the catalogue | `Librarian.addItem(catalogue, item)` → `Catalogue.addItem(item)` | `Catalogue`, `Item` |
| waive a member's late fee | `Librarian.waiveLateFee(member)` → `Member.setLateFee(0)` | `Member` |
| "can be borrowed for three weeks / one week" | `BorrowableItem.getLoanPeriodDays()` | `Loan` (computes its due date from it) |
| "cannot be borrowed at all" | `ReferenceItem` does **not** implement `Borrowable` | — |

### 3. Inheritance vs. interface

- **Book vs. DVD → a field, not subclasses.** They have identical behaviour and
  differ only in one value. Subclasses that only override a constant are
  unnecessary, so `BorrowableItem` stores `itemType` and `loanPeriodDays`.
  (If books and DVDs later gain real behavioural differences, splitting them
  into subclasses would be the next refactoring.)
- **Reference-only vs. borrowable → an interface.** Borrowing is a capability
  that only some items have. Putting `borrow()` on `Item` and having
  `ReferenceItem` throw an exception would violate the Liskov Substitution
  Principle: code holding an `Item` couldn't trust `borrow()`. Instead,
  `Borrowable` is realized only by `BorrowableItem`, so the type system prevents
  borrowing a reference item at compile time.
- **Member and Librarian → abstract supertype `LibraryUser`.** Both are people
  the library knows about and both log in with an id, so the shared state (`id`,
  `name`) and behaviour (`logIn`) move up. The spec does *not* say whether a
  librarian can also borrow; I've assumed not. If librarians can borrow, making
  `Librarian` extend `Member` (or adding a role) would be the alternative.

### 4. Diagram

See `plantuml/exercises/library-uml-starter.puml`. Summary of the relationships:

- `Item <|-- BorrowableItem`, `Item <|-- ReferenceItem`
- `Borrowable <|.. BorrowableItem`
- `LibraryUser <|-- Member`, `LibraryUser <|-- Librarian`
- `Catalogue o-- Item` (aggregation: the catalogue holds many items)
- `BorrowableItem -- Loan` (0..1 current loan), `BorrowableItem *-- Hold`
  (composition: a hold doesn't exist without its item)
- `Loan --> Member`, `Hold --> Member`, `Member --> Hold`
- `Librarian ..> Catalogue`, `Librarian ..> Member` (dependencies: uses them in
  method parameters)

---

## Chapter 8, Question 2: scenario walk-through

**Scenario:** *A member places a hold on an item that is currently on loan.*

| # | Step | Responsible | Collaborators | Gap found → fix |
|---|---|---|---|---|
| 1 | Member logs in with their member number. | `LibraryUser.logIn(id)` | — | — |
| 2 | Member identifies the item by catalogue number. | `Catalogue.find(catalogueNumber)` | `Item` | *First pass:* no class could look items up → added `Catalogue.find`. |
| 3 | System checks that the item can be borrowed at all. | Type check: is the `Item` a `Borrowable`? | `Borrowable` | A `ReferenceItem` can't be held, since it never goes on loan. The interface makes this check explicit. |
| 4 | System checks that the item is currently on loan. | `BorrowableItem.isOnLoan()` | `Loan` | *First pass:* nothing knew about loans → added `Loan` and `BorrowableItem.currentLoan`. |
| 5 | System creates the hold. | `BorrowableItem.placeHold(member)` | `Hold`, `Member` | *First pass:* nowhere to remember the hold → added the `Hold` class and `BorrowableItem.holds`. |
| 6 | Member can see their own holds. | `Member.holds` | `Hold` | Added the `Member --> Hold` association so a member can list holds without scanning every item. |
| 7 | When the item is returned, the next holder is found. | `BorrowableItem.returnItem()` | `Hold`, `Member` | This step is why the item keeps the hold list in order (first come, first served). |

After these fixes, a second run through the scenario completes with no missing
responsibilities. The diagram has stabilized.

**Which class should know whether an item is currently on loan?**

1. **`BorrowableItem`** (my choice): it holds a reference to its `currentLoan`,
   and `isOnLoan()` returns `currentLoan != null`.
   - *Makes easy:* answering "is this item available?" in O(1) once you have
     the item, which is exactly what the hold scenario needs (step 4).
   - *Makes awkward:* the loan is now recorded in two places (the item and the
     member's loan list), so `borrow`/`returnItem` must keep both in sync.
2. **`Member`**: each member keeps their list of loans, and an item is on loan if
   any member's list contains it.
   - *Makes easy:* "what does this member have out?" and late-fee calculation.
   - *Makes awkward:* "is this item on loan?" requires searching every member,
     which is slow and makes `Member` responsible for something about items.
3. **A separate `LoanRegistry`/`Catalogue` service** that maps catalogue numbers
   to loans.
   - *Makes easy:* one source of truth, with no duplicated state.
   - *Makes awkward:* items become passive data, and every availability check has
     to go through the registry (more coupling to a central class).

---

## Chapter 8, Question 3: from a user story to a use case

**Name:** Reserve a study room
**Primary actor:** Student

**Preconditions**
- The student is signed in.
- The student has selected a room, a date, and a time slot.

**Trigger:** The student submits the reservation request.

**Success outcome (postcondition):** A reservation for that room, date, and time
exists in the system under the student's name. No other reservation for the
same room overlaps it, and the student has seen a confirmation.

**Main success scenario**
1. The student submits a reservation request for the selected room, date, and
   time.
2. The system verifies that the room has no existing reservation overlapping the
   requested time.
3. The system records the reservation for the student.
4. The system displays a confirmation showing the room, date, and time.

**Extensions**
- **2a. The room is no longer available** (another reservation for an overlapping
  time was made after the student selected it):
  1. The system does not create a reservation.
  2. The system tells the student that the room is no longer available for that
     time and shows other available rooms/times.
  3. *State:* unchanged. The student may make a new selection and resume at
     step 1.
- **2b. The student already has a reservation that overlaps the requested time**
  (another plausible extension):
  1. The system does not create a reservation.
  2. The system tells the student that they already have a booking at that time
     and shows it.
  3. *State:* unchanged. The student can cancel the existing booking or choose a
     different time.

**Review checklist**
- *One user goal?* Yes: reserving a single room for a single time.
- *Preconditions as facts?* Yes: "is signed in" and "has selected", not steps.
- *Steps are actor actions or observable system responsibilities?* Yes, with no
  UI widgets, classes, methods, or database tables named.
- *Alternate paths separated?* Yes, as extensions tied to step 2.
- *Testable success outcome?* Yes: one non-overlapping reservation exists and a
  confirmation is shown.
- *Scope:* narrower than the epic "manage all of my room bookings" and broader
  than the implementation task "build the room-booking form."
