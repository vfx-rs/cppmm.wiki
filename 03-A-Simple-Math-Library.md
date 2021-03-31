Let's look at something a bit closer to our ultimate goal to start exploring some more advanced features of the bindings. To do this, we'll switch to binding a simple 3d vector type inspired by Imath
```c++
// file: 03_math/include/math.hpp

#include <math.h>

// Define the internal versioned namespace
#define MYMATH_INTERNAL_NAMESPACE Mymath_1_1

// Declare everything in the versioned namespace
namespace MYMATH_INTERNAL_NAMESPACE {

// A simple 3d vector type
struct Vec3 {
    float x;
    float y;
    float z;

    // Default 0-initialize
    Vec3() : x(0), y(0), z(0) {}
    // Initialize all members
    Vec3(float x, float y, float z) : x(x), y(y), z(z) {}
    // Initialize all members with a single value
    Vec3(float v) : x(v), y(v), z(v) {}
    // Copy constructor
    Vec3(const Vec3& v) : x(v.x), y(v.y), z(v.z) {}

    float length() const { return sqrt(x * x + y * y + z * z); }
};

} // namespace MYMATH_INTERNAL_NAMESPACE

// Pull all symbols into public namespace
namespace Mymath {
using namespace MYMATH_INTERNAL_NAMESPACE;
}

```
The type itself is a straightforward vector with overloaded constructors and a method to get its length. but there's some shenanigans going on with the namespacing. What's happening is that everything's being declared in the namespace `Mymath_1_1` then re-exported in the public `Mymath` namespace. So users of the code use `Mymath::Vec3` but the symbols actually resolve to `Mymath_1_1::Vec3`. This namespace versioning allows client code to avoid symbol-resolution hell if multiple versions of the library end up linked into the same program (often through complex dependency trees), and is a common trick in VFX libraries.

This means that a straightforward binding would look something like this:
```c++
#include <math.hpp>

#include <cppmm_bind.hpp>

namespace cppmm_bind {

namespace Mymath_1_1 {

struct Vec3 {
    using BoundType = ::Mymath_1_1::Vec3;

    Vec3();
    Vec3(float x, float y, float z);
    Vec3(float v);
    Vec3(const ::Mymath_1_1::Vec3& v);

    float length() const;
};

} // namespace Mymath_1_1

} // namespace cppmm_bind

```

Remember that to bind the copy constructor we specify the *target type* not the binding type.