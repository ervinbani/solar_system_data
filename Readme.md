# The Solar System Project

## Overview

This project demonstrates JavaScript data manipulation using arrays and objects to represent planetary data. The project is divided into two parts, each showcasing different ways to structure and work with complex data about our solar system.

## What I Built

### Part 1: Array of Planet Objects

I created an array called `solarSystem` containing objects for each planet. Each planet object includes:

- `name`: The planet's name
- `ringSystem`: Boolean indicating if the planet has rings
- `moons`: Array of moon names

**Key Operations Performed:**

1. Accessed Jupiter's moons array directly
2. Retrieved Neptune's specific moon "Nereid" using nested array indexing
3. Added a fictional moon "Endor" to Venus
4. Added Pluto as a new planet object to the array
5. Dynamically added Earth's diameter property
6. Modified Mercury's ring system status
7. Updated Uranus' moon name from "Umbriel" to "Oberon"
8. Filtered and displayed only planets with ring systems using a loop

### Part 2: Nested Object Structure

I worked with a more complex data structure called `system`, where each planet is a property containing detailed astronomical data including:

- Physical properties (mass, density, radius)
- Orbital characteristics (period, velocity, eccentricity)
- Other attributes (tilt, satellites, inclination)

**Key Operations Performed:**

1. Accessed individual planet properties (Mercury's mass, Venus' eccentricity)
2. Performed calculations across multiple planets (satellite count sum)
3. Used conditional logic to handle inconsistent data types
4. Calculated and compared planetary momentum values

## REFLECTIONS

### Reflection 1: Data Organization and Accessibility

Working with arrays of objects and nested object structures revealed the power of combining these data types for real-world data representation. In Part 1, using an array of planet objects allowed me to maintain order (planets by distance from the sun) while providing structured data for each planet. This combination made it easy to iterate through planets sequentially while accessing specific properties like `solarSystem[4].moons` for Jupiter's moons.

However, I noticed that accessing data required knowing exact array indices, which can be fragile if the array order changes. The nested object approach in Part 2 proved more intuitive for direct access (`system.mercury.mass`) but made iteration more complex since you can't easily loop through planets in order without additional steps.

### Reflection 2: Data Consistency and Type Safety

The combination of objects and arrays highlighted important considerations about data consistency. In Part 1, the moons arrays were consistently structured, making operations predictable. But in Part 2, I encountered mixed data types (like Jupiter's satellites being a string "69" while others were numbers), which required conditional checking with `typeof`.

This experience taught me that when combining objects and arrays, maintaining consistent data types and structures is crucial for reliable operations. The flexibility of JavaScript allows for mixed types, but it requires careful handling to avoid errors. For example, when calculating the satellite sum, I had to ensure all values were numbers, and when checking Mercury's `radiusp` property, I needed to handle the string "same" appropriately.

## Technologies Used

- JavaScript (ES6+)
- Node.js for execution
- Object manipulation and array methods
- Conditional logic and loops

## How to Run

```bash
node index.js
```

## Key Learning Outcomes

- Mastered array and object manipulation in JavaScript
- Learned to work with nested data structures
- Practiced accessing and modifying complex data
- Gained experience with data type checking and handling
- Improved skills in iterating through combined data structures
