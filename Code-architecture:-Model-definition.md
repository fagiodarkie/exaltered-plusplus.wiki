# Model definition: enums and classes

To achieve extensibility, the basic bricks of the model (character Attributes, Abilities, Virtues and so on) were implemented as `enum class`es. This approach ensures that the right entity is being referenced at any given moment, while also allowing extensibility.

## Example: the Abilities

Let's take a look at Abilities for instance.
_The examples below are taken from `ability_names.h`_

### Enum definition
```
namespace ability
{
  enum class ability_enum
  {
    MELEE_LIGHT = 0, MELEE_MEDIUM, MELEE_HEAVY, ARCHERY, THROWN, MARTIAL_ARTS, RESISTANCE, STEALTH, DODGE, ATHLETICS,
    WAR, TECHNOLOGY, MANEUVER, MEDITATION, MEDICINE, LOGIC, ACADEMICS, CRAFT, ECONOMY, AWARENESS,
    PERFORMANCE, PRESENCE, DECEIT, POLITICS, DIPLOMACY, INTIMIDATION, INTEGRITY, RELATIONS, INTENTIONS, EMPATHY
  };
```

This is the list of Abilities, revisited as per our design. This list can be extended at any given moment. Having them as `enums` will allow us to reference particular Abilities in a specific way, such as using `ability_enum::ATHLETICS` to compute the liftable weight of the character.

### The list
Along with the enum declaration, we usually declare a list:

```
  static const std::list<ability_enum> ABILITIES = {
    ability_enum::MELEE_LIGHT, ability_enum::MELEE_MEDIUM, ability_enum::MELEE_HEAVY, ability_enum::ARCHERY, ability_enum::THROWN, ability_enum::MARTIAL_ARTS, ability_enum::RESISTANCE, ability_enum::STEALTH, ability_enum::DODGE, ability_enum::ATHLETICS,
    ability_enum::WAR, ability_enum::TECHNOLOGY, ability_enum::MANEUVER, ability_enum::MEDITATION, ability_enum::MEDICINE, ability_enum::LOGIC, ability_enum::ACADEMICS, ability_enum::CRAFT, ability_enum::ECONOMY, ability_enum::AWARENESS,
    ability_enum::PERFORMANCE, ability_enum::PRESENCE, ability_enum::DECEIT, ability_enum::POLITICS, ability_enum::DIPLOMACY, ability_enum::INTIMIDATION, ability_enum::INTEGRITY, ability_enum::RELATIONS, ability_enum::INTENTIONS, ability_enum::EMPATHY
  };
```

Which mimics the .Net or Java equivalent of "cycling through the possible values of the enum". This allows the code to cycle without providing explicit values, while retaining a single point of control for the possible values. Different lists may be created for different purposes.

### The maps

```
  static const std::map<ability_enum, std::string> ABILITY_NAME {
    { ability_enum::MELEE_LIGHT,      ABILITY_MELEE_LIGHT     },
    { ability_enum::MELEE_MEDIUM,     ABILITY_MELEE_MEDIUM    },
    ...
   };
```

Many behaviours of the app are actually driven by maps. Maps encapsulate various needs, such as:
* categorisation
* labeling
* collection

By filling a static map, we are promoting a data-driven flow that can be customised by just changing the associations. 

## Building over enums: classes
Over the `enum` strata there are always classes organising them into logical pieces. A nice example is the `ability_name` class, that breaks the encapsulation principle by behaving more like a primitive data type than an actual class. It is possible to use it as a map key because it implements the necessary operators for comparison and sorting, and still relates pretty closely to the underlying enum.

```
  class ability_name : public Serialisable {
  public:
    ability_enum ability_type;
    std::string subability;

    ability_name(ability_enum ab = ability_enum::CRAFT, std::string dec = ability_declination::NO_DECLINATION);
    ability_name(const ability_name& other);

    operator std::string() const;
    bool operator==(const ability_name& other) const;
    bool operator< (const ability_name& other) const;
    std::string name() const;

    void serialisation() override;
    virtual ~ability_name() { }
  };
```

More feature-rich classes (such as `ability`) offer a heavier interface:

```
  class ability : public Serialisable
  {
  public:
    ability();
    ability(const ability_name& name, unsigned int value = 0);
    ability(const ability& o);
    ability& operator=(const ability& o);

    operator unsigned int() const;
    operator std::string() const;
    operator ability_name() const;
    unsigned int operator+(unsigned int other) const;
    int operator+(int other) const;
    double operator+(double other) const;
    void operator=(unsigned int new_value);
    void operator+=(unsigned int new_value);
    void operator-=(unsigned int new_value);
    void operator++();
    void operator--();

    bool operator<(const ability& other) const;
    ability_name name() const;

    unsigned int value() const;
    bool favored() const;

    void set_value(unsigned int new_value);
    void set_favored(bool favored = true);

    std::vector<specialisation> specialisations() const;
    class specialisation get(const std::string& name) const;
    class specialisation& get(const std::string& name);

    int operator[](const std::string& specialisation_name) const;

    bool has(const std::string& specialisation_name) const;
    void add(const class specialisation& new_specialisation);
    void add(std::string&& new_specialisation_name, unsigned int initial_value);
    void set(const std::string& specialisation_name, unsigned int new_value);
    void increase(const std::string& specialisation_name, unsigned int add_value = 1);
    void remove(const std::string& specialisation_to_remove);

    bool operator==(const ability& other) const;

    virtual ~ability() {}
    virtual void serialisation() override;
  }
```

Let's take a closer look.

### Constructor methods
```
    ability();
    ability(const ability_name& name, unsigned int value = 0);
    ability(const ability& o);
    ability& operator=(const ability& o);
```
The empty constructor is needed for map values, as per std specification. An `ability` is usually defined by its name, complete with declination if any, and has a non-negative value. We also need to redefine copy constructor and assignment operator, since we have defined an empty constructor.

### Ability as number or as name
```
    operator unsigned int() const;
    operator std::string() const;
    operator ability_name() const;
    unsigned int operator+(unsigned int other) const;
    int operator+(int other) const;
    double operator+(double other) const;
    void operator=(unsigned int new_value);
    void operator+=(unsigned int new_value);
    void operator-=(unsigned int new_value);
    void operator++();
    void operator--();
```
Around the game table you would usually say "add Melee to your Dexterity to compute your precision pool". In an attempt to explore the boundaries of OOP and DDD (Domain-Driven Design, not Deadly Diamond of Death), we're explicitly allowing that exact reasoning: the possibility of adding together abilities, or mixing abilities and integers.