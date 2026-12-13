## Step 1

```mermaid
classDiagram
    class Restaurant {
        -name: string
        -address: string
        +getName() string
    }
```

## Step 4

| Line | Will it be underlined in red? Which symbol in the diagrams of Steps 1 and 3 tells you? | The error message |
|---|---|---|
| (a) | yes, <<abstract>> | Cannot create an instance of an abstract class. |
| (b) | yes, #category()* string | Property 'category' is protected and only accessible within class 'MenuItem' and its subclasses. |
| (c) | yes, -name: string | Property 'name' is private and only accessible within class 'Customer'. |

## Step 5

(a) yes, `0..*` at the `Order` end
(b) no, `1` at the `Customer` end
(c) yes, `0..*` at the `OrderLine` end
(d) no, `1` at the `MenuItem` end

## Step 6

There would be nowhere to store the quantity for each item, or the same item would have to be duplicated in the list and subtotal logic would be messy.

## Step 7

An `Order` owns its `OrderLine`s (they do not exist outside it), whereas an `OrderLine` only references a `MenuItem` that exists independently on the menu.

## Step 8

(a) No, the diagram shows an undirected association, which only means the two classes are linked; it does not require both sides to store a field. Here `Order` holds `customer`, which is enough to represent the link.
(b) Neither is strictly wrong, because an order is built step by step before it is finalized. To make them agree, either change the diagram to `0..*` at the `OrderLine` end, or require at least one item and quantity in the `Order` constructor.

## Part B diagram

```mermaid
classDiagram
    class Trackable {
        <<interface>>
        +location() string
    }
    class Courier {
        -name: string
        -position: string
        +getName() string
        +moveTo(place: string) void
        +location() string
    }
    class DeliveryBike {
        -plate: string
        -gpsFix: string
        +location() string
    }
    class DeliveryZone {
        -name: string
        +getName() string
        +addCourier(courier: Courier) void
        +removeCourier(courier: Courier) boolean
        +firstAvailable() Courier | undefined
    }
    class Dispatcher {
        +assign(orderRef: string, zone: DeliveryZone) string | undefined
    }
    Trackable <|.. Courier
    Trackable <|.. DeliveryBike
    DeliveryZone "0..*" o-- "0..*" Courier : has
    Dispatcher ..> DeliveryZone
    Dispatcher ..> Courier
```

## Step 10

Prediction 2:
Moussa
undefined Moussa Médina

Question 5:
`plateau.removeCourier(moussa);` and `medina.addCourier(moussa);` show composition is wrong, because Moussa continues to exist after leaving `plateau` and moves to `medina`.

## Step 11

`Dispatcher` would need a field storing a `DeliveryZone` (instead of only receiving it as a parameter in `assign`).

## Step 12

| Relationship | Line number in `dispatch.ts` | That line of code |
|---|---|---|
| `Courier` realizes `Trackable` | 5 | `class Courier implements Trackable {` |
| `DeliveryBike` realizes `Trackable` | 27 | `class DeliveryBike implements Trackable {` |
| `DeliveryZone` aggregates `Courier` | 43 | `private couriers: Courier[] = [];` |
| `Dispatcher` depends on `DeliveryZone` | 70 | `assign(orderRef: string, zone: DeliveryZone): string | undefined {` |
| `Dispatcher` depends on `Courier` | 71 | `const courier = zone.firstAvailable();` |

## Step 13

Prediction 3:
6500 5000
26500 25000

Both orders hold a reference to the exact same `OrderLine` object, so changing the quantity on Awa's line also changed Fatou's copy.

## Step 14

The claim that each order line belongs to exactly one order is false. `getLines()` hands the internal `OrderLine` objects out of the order, and `addExistingLine()` takes an external `OrderLine` in, allowing two orders to share the same line.

## Step 16

The is-a test fails first, because a courier is not a customer (sharing `name` and `phone` does not make one a subtype of the other). Instead, keep `Courier` and `Customer` as separate classes (or have both use a shared `ContactInfo` class via composition).

## Step 17

```mermaid
classDiagram
    class PromoCalculator
    class Order
    class Menu
    class MenuSection
    class MenuItem
    class Restaurant
    class Courier
    PromoCalculator ..> Order
    Menu "1" *-- "1..*" MenuSection
    MenuSection "0..*" o-- "0..*" MenuItem
    Restaurant "0..*" -- "0..*" Courier
```

| # | Relationship | Reason, in one sentence |
|---|---|---|
| 1 | Dependency | `PromoCalculator` only uses `Order` as a parameter and keeps no reference to it. |
| 2 | Composition | `Menu` creates and owns its `MenuSection`s, which mean nothing outside it. |
| 3 | Aggregation | `MenuSection` groups `MenuItem`s, and the same item can be shared across several sections. |
| 4 | Association | `Restaurant` and `Courier` work together in a many-to-many relationship without whole-part ownership. |

## Part E — first draft

```mermaid
classDiagram
    class Insurable {
        <<interface>>
        +insuranceExpiry() Date
    }
    class Vehicle {
        <<abstract>>
        -plateNumber: string
        -seatingCapacity: number
        +insuranceExpiry() Date
    }
    class Minibus
    class Taxi {
        -farePerKm: number
    }
    class Route {
        -name: string
    }
    class Stop {
        -name: string
    }
    class Driver {
        -name: string
        -licenceNumber: string
        +insuranceExpiry() Date
    }
    class Trip {
        -date: Date
    }
    class Ticket {
        -number: string
        -price: number
    }
    class FareCalculator {
        +computePrice(route: Route, stops: number) number
    }
    Vehicle <|-- Minibus
    Vehicle <|-- Taxi
    Insurable <|.. Vehicle
    Insurable <|.. Driver
    Minibus "0..*" -- "1" Route : serves
    Trip "0..*" -- "1" Driver : driven by
    Trip "0..*" -- "1" Vehicle : uses
    Trip "0..*" -- "1" Route : follows
    Trip "1" *-- "1..*" Ticket : sells
    Route "0..*" o-- "1..*" Stop : ordered stops
    FareCalculator ..> Route : uses
```

## Part E — final

```mermaid
classDiagram
    class Insurable {
        <<interface>>
        +insuranceExpiry() Date
    }
    class Vehicle {
        <<abstract>>
        -plateNumber: string
        -seatingCapacity: number
        +insuranceExpiry() Date
    }
    class Minibus
    class Taxi {
        -farePerKm: number
    }
    class Route {
        -name: string
    }
    class Stop {
        -name: string
    }
    class Driver {
        -name: string
        -licenceNumber: string
        +insuranceExpiry() Date
    }
    class Trip {
        -date: Date
    }
    class Ticket {
        -number: string
        -price: number
    }
    class FareCalculator {
        +computePrice(route: Route, stops: number) number
    }
    Vehicle <|-- Minibus
    Vehicle <|-- Taxi
    Insurable <|.. Vehicle
    Insurable <|.. Driver
    Minibus "0..*" --> "1" Route : serves
    Trip "0..*" --> "1" Driver : driven by
    Trip "0..*" --> "1" Vehicle : uses
    Trip "0..*" --> "1" Route : follows
    Trip "1" *-- "0..*" Ticket : sells
    Route "0..*" o-- "1..*" Stop : ordered stops
    FareCalculator ..> Route : uses
```

| Classes | Relationship | Requirement sentence that justifies it |
|---|---|---|
| `Minibus`, `Vehicle` | Generalization | "Each vehicle is either a minibus ... or a taxi." |
| `Taxi`, `Vehicle` | Generalization | "Each vehicle is either a minibus ... or a taxi." |
| `Vehicle`, `Insurable` | Realization | "Vehicles and drivers must both be able to report insuranceExpiry(): Date. They are not the same kind of thing." |
| `Driver`, `Insurable` | Realization | "Vehicles and drivers must both be able to report insuranceExpiry(): Date. They are not the same kind of thing." |
| `Minibus`, `Route` | Association | "a minibus (which serves one fixed route)" |
| `Trip`, `Driver` | Association | "A trip records a date, the driver, the vehicle and the route. A driver makes many trips" |
| `Trip`, `Vehicle` | Association | "A trip records a date, the driver, the vehicle and the route. ... and so does a vehicle." |
| `Trip`, `Route` | Association | "A trip records a date, the driver, the vehicle and the route." |
| `Trip`, `Ticket` | Composition | "During a trip, tickets are sold. A ticket ... belongs to exactly one trip, and means nothing without it." |
| `Route`, `Stop` | Aggregation | "A route has a name and an ordered list of stops. The same stop, for example Colobane, is used by several routes." |
| `FareCalculator`, `Route` | Dependency | "A fare calculator computes a ticket price from a route and a number of stops travelled. It keeps nothing." |

(a) `Route` to `Stop` was hardest because stops are part of a route, so composition felt tempting; the sentence saying the same stop is used by several routes decided aggregation instead.

(b)
1. Changed `Trip *-- Ticket` multiplicity from `1..*` to `0..*`, because a trip can start before any tickets are sold or run with zero tickets.
2. Changed the associations from `Trip` and `Minibus` to navigable arrows (`-->`), because `Trip` records its driver, vehicle, and route, and `Minibus` serves a fixed route.
