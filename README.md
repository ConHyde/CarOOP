# CarOOP

A small C# console project that teaches **object-oriented programming** through cars.
Every OOP pillar appears in a real, runnable class — read the code, then run it.

## Run it

```bash
dotnet run
```

`Program.cs` builds three cars that share one `GloveBox`, sets each car's sound, then
prints them — so polymorphism is visible in the output.

## The four pillars, in this codebase

### 1. Classes & Objects
A **class** is a blueprint; an **object** is one instance built with `new`.

```csharp
// Program.cs
Car alexasCar = new Car("Nissan", "GTR", "VIN8912839127", glovebox);
SportsCar connorsCar = new SportsCar("Lambo", "Merci", "VIN891839182391", glovebox, true);
```

`Car`, `SportsCar`, `ItalianSportsCar`, and `FlyingCar` are classes; `alexasCar` and
`connorsCar` are objects.

### 2. Encapsulation
State is exposed deliberately, not wholesale. In [`Classes/Car.cs`](Classes/Car.cs):

- `VIN` is a **`private` property** — internal only. It's surfaced read-only through
  the computed property `CarInfo => VIN`.
- `GloveBoxVolume` is a **computed property** that derives its value from the glovebox
  dimensions and guards against zero-size boxes — callers can't set a wrong volume.

```csharp
private string VIN { get; set; }
public string CarInfo => VIN;                 // read-only window onto private state
public int GloveBoxVolume                     // derived, validated, not settable
{
    get
    {
        if (GloveBox.DepthCm == 0 || GloveBox.WidthCm == 0 || GloveBox.HeightCm == 0)
            return 0;
        return GloveBox.DepthCm * GloveBox.WidthCm * GloveBox.HeightCm;
    }
}
```

### 3. Inheritance
`Car` is the base. Subclasses reuse its setup via `: base(...)` and add their own parts.
This project shows a **three-level** chain plus a sibling branch:

```
Car
├── SportsCar          (adds bool Convertible)
│   └── ItalianSportsCar
└── FlyingCar          (adds IsFlying, FlyCar())
```

```csharp
// Classes/SportsCar.cs
public class SportsCar : Car
{
    public SportsCar(string make, string model, string vin, GloveBox gloveBox, bool convertible)
        : base(make, model, vin, gloveBox)   // reuse Car's constructor
    {
        Convertible = convertible;
    }
    public bool Convertible { get; set; }
}
```

### 4. Polymorphism
`Car` marks `SetCarSound()` as **`virtual`** (a default that may be replaced).
`ItalianSportsCar` **`override`**s it. Calling the same method on different cars yields
different results — that's polymorphism.

```csharp
// Classes/Car.cs
public virtual void SetCarSound() { CarSound = "Brum"; }

// Classes/ItalianSportsCar.cs
public override void SetCarSound() { CarSound = "Purrrrrrr"; }
```

```
connorsCar.SetCarSound();  // SportsCar  -> "Brum"      (inherited default)
aewinsCar.SetCarSound();   // Italian    -> "Purrrrrrr" (overridden)
```

## Beyond the four pillars

- **Composition** — a `Car` *has-a* [`GloveBox`](Classes/GloveBox.cs) (an object holding
  another object), distinct from inheritance's *is-a*.
- **Enums** — [`Enums/ColourEnum.cs`](Enums/ColourEnum.cs) gives `Colour` a fixed set of
  valid values; `ColourString => Colour.ToString()` exposes it as text.

## Project layout

```
Program.cs              Entry point — builds cars and exercises them
Classes/
  Car.cs                Base class (encapsulation, virtual method, composition)
  SportsCar.cs          Inherits Car
  ItalianSportsCar.cs   Inherits SportsCar, overrides SetCarSound()
  FlyingCar.cs          Inherits Car, adds flying behaviour
  GloveBox.cs           Composed object
Enums/
  ColourEnum.cs         Car colour options
docs/
  learn.html            Interactive, in-browser lesson + quiz for these concepts
```

## Interactive lesson

Open [`docs/learn.html`](docs/learn.html) in any browser for a step-by-step, hands-on
walkthrough of these pillars (no build required) — a visual companion to the code above.
