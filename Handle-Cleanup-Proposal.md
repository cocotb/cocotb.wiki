The current set of classes for dealing with cocotb handles are a mess. There are a multitude of ways to get and set values on handles. This issue occurred because the (ab)use of `__getattr__` for looking up children handles overlaps with the namespace for methods and attributes on the handle. There are "private" attributes on these classes that are really public in an attempt to avoid the same problem. The class hierarchy is poorly set up with instantiable classes being in the middle of the hierarchy and children not being subtypes (typical of those who treat inheritance primarily as a way of implementation reuse and not for describing subtypes). Finally, there are unnecessary types in the hierarchy: `ConstantObject` should simply be folded into the value objects, and `NonConstantObject` could be folded into another type; these types provide no value.

## Proposed Changes

### Use `__getitem__` for child handle look up

This solves the issue with namespace collision between methods and children lookup. At the same time it can also support names which `__getattr__` cannot, like escaped names in VHDL. While it may be less "pretty" overall and slightly more verbose, it works without corner cases. Additionally, we can make public attributes truly public, provide a single way to get and set values on value handles, and remove some of the unnecessary machinations in place to work around namespace collision.

### Remove `ConstantObject`

This requires us to provide an attribute that tells the user whether the value is constant or not, and also prevent setting values on constant objects. This is fairly straightforward and can be done without the other modifications.

### Remove `NonConstantObject`

All this class defines is `drivers` and `loads` which can be integrated into the base unit value object class. Arrays do not have these, only unit values. This is fairly straightforward and can be done without the other modifications.

### Provide a record value object

Both SV and VHDL provide value types with named sub elements: classes, interfaces, and records. However the GPI does not have the concept of a named hierarchical value object. This could be provided to allow users to set values of records objects with a single set by leveraging dataclasses, dictionary, or similar. In addition to GPI changes, a new class in the handle type hierarchy would have to be added.

### Special case modules/entities and interfaces (???)

Add a special case for the hierarchy object for Verilog modules, VHDL entities, and SystemVerilog Interfaces to provide access to port discovery and iteration.

### Better support VHDL enum and physical types

Perform introspection on enums and physical types and provide Python types to model the VHDL types. Users shouldn't have to understand how their simulator encodes VHDL enums to be able to set a value.

### Move object introspection into `lazy_property`s

Object properties like definition name and file, name, type, and everything dependent on that into `lazy_property`s to speed up object creation.

### Cleanup type hierarchy

Currently `NonHIerarchyIndexableObject` is the base class of the other value objects. This means that all value objects are indexable, which is a falsehood. This object should be split into another branch from `NonHierarchyObject`.

Similarly `ModifiableObject` is not just a base class for all unit value types, it acts as the class for Verilog nets and VHDL std_logic_vector meaning all other unit types will have the same interfaces as net types, which is a falsehood. `ModifiableObject` should be a base class that makes no assumptions about the type of values it handles, and logic handles should be split out into another type: `LogicObject`.

```python
class SimHandleBase:
    """None-instantiable. Base class for all simulator objects. Provides common info about handle: path, file/line of declaration, etc."""

class RegionObject(SimHandleBase):
    """Non-instantiable. Base class for all purely hierarchical objects."""

class HierarchyObject(RegionObject):
    """Scopes and the like"""

class HierarchyArrayObject(RegionObject):
    """Generate loops and the like"""

class ModuleObject(HierarchyArrayObject):
    """
    Special case of HierarchyArrayObject for modules/entities. Provides ports.
 
    Does not currently exist, can be left out of the initial refactor
    """

class NonHierarchyObject(SimHandleBase):
    """Non-instantiable. Base class for all value objects. Provides interface for getting/setting values, checking constness."""

class RecordObject(NonHierarchyObject):
    """Class, interface, and record values"""

class NonHierarchyIndexableObject(NonHierarchyObject):
    """Array values"""

class ModifiableObject(NonHierarchyObject):
    """Non-instantiable. Provides driver and loads. For unit values"""

class StringObject(ModifiableObject):
    ...

class IntegerObject(ModifiableObject):
    ...

class FloatObject(ModifiableObject):
    ...

class EnumObject(ModifiableObject):
    """
    Ideally provides values as a Python enum using the enum names

    This doesn't exist yet and can be left out of the initial refactor
    """

class PhysicalObject(ModifiableObject):
    """
    Ideally provides value and units

    This doesn't exist yet and can be left out of the initial refactor
    """

class LogicObject(ModifiableObject):
    """Special cases VPI NET and REGs, and VHPI std_logic_vectors"""
```