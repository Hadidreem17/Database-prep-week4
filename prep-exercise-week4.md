// authors
{
  _id: ObjectId("665f1a9bb3c1a2a1a1a1a1a"),
  name: "Gordon Ramsay",
  email: "<gordon@example.com>"
}

// categories
{
  _id: ObjectId("665f1b2cb3c1a2a1a1a1b2"),
  name: "Italian"
}

// recipes
{
  _id: ObjectId("66600123b3c1a2a1a1a1c99"),
  title: "Spaghetti Bolognese",
  description: "Classic Italian pasta with a rich meat sauce.",
  categoryId: ObjectId("665f1b2cb3c1a2a1a1a1b2"),   // reference to categories
  cuisine: "Italian",
  isVegetarian: false,
  isVegan: false,
  needsBaking: false,
  authorId: ObjectId("665f1a9bb3c1a2a1a1a1a1a"),    // reference to authors
  ingredients: [
    { name: "Spaghetti",    quantity: "200", unit: "g" },
    { name: "Minced beef",  quantity: "300", unit: "g" },
    { name: "Tomato sauce", quantity: "200", unit: "ml" },
    { name: "Onion",        quantity: "1",   unit: "pc" }
  ],
  steps: [
    "Boil water and cook the spaghetti according to package instructions.",
    "Fry the minced beef until browned.",
    "Add the chopped onion and cook until soft.",
    "Add tomato sauce and simmer for 15–20 minutes.",
    "Serve the sauce over the spaghetti."
  ],
  createdAt: ISODate("2025-02-01T10:00:00Z")
}

Embedded inside recipes:

ingredients (array of subdocuments)

steps (array of strings)

Reasoning:

Ingredients and steps are tightly coupled to the recipe.

They are not reused independently across recipes.

It is very convenient to read a full recipe (with ingredients and steps) in a single query.

The number of ingredients and steps per recipe is limited, so documents will not grow excessively large.

Normalized (separate collections):

authors (referenced via authorId)

categories (referenced via categoryId)

Reasoning:

Authors are shared across many recipes, and I may want to list all recipes by a specific author or update an author’s email in one place.

Categories are reused across many recipes. Keeping them normalized helps avoid spelling inconsistencies and makes it easy to manage categories (add/remove/rename).

db.recipes.insertOne({
  title: "Spaghetti Bolognese",
  description: "Classic Italian pasta with a rich meat sauce.",
  categoryId: ObjectId("665f1b2cb3c1a2a1a1a1b2"),
  cuisine: "Italian",
  isVegetarian: false,
  isVegan: false,
  needsBaking: false,
  authorId: ObjectId("665f1a9bb3c1a2a1a1a1a1a"),
  ingredients: [
    { name: "Spaghetti",    quantity: "200", unit: "g" },
    { name: "Minced beef",  quantity: "300", unit: "g" },
    { name: "Tomato sauce", quantity: "200", unit: "ml" }
  ],
  steps: [
    "Boil water and cook spaghetti.",
    "Cook the minced beef.",
    "Add tomato sauce and simmer."
  ],
  createdAt: new Date()
});

db.recipes.find({ isVegetarian: true });

const category = db.categories.findOne({ name: "Italian" });

db.recipes.find({ categoryId: category._id });

I decided to embed data when:

It is logically “owned” by the recipe and does not need to be shared with other documents.

I rarely (or never) need to query it on its own.

Its size is reasonably small per document.

This is why ingredients and steps are embedded directly inside recipes.

I decided to keep authors and categories normalized because:

They are shared across many recipes.

They have meaning outside the context of a single recipe.

I may need to manage them independently (e.g. change author email, list all categories, analytics per category, etc.).

Assumptions:

The number of ingredients and steps per recipe is relatively small.

The number of authors and categories is much smaller than the number of recipes.

Typical read operations will ask for “a full recipe” rather than “all ingredients across all recipes”.

It is acceptable to perform a second query to resolve authorId or categoryId when needed.
If I had to choose at the start between PostgreSQL and MongoDB for this recipes database, I would probably choose MongoDB, for the following reasons:

A recipe fits naturally into a document structure (title, description, flags, ingredients, steps), which is very close to MongoDB’s JSON-like documents.

The schema is likely to evolve over time (e.g. adding fields like prep_time, difficulty, servings, rating, tags), and MongoDB handles evolving schemas more easily than a strict relational schema.

The most common operation in a recipes app is: “fetch one recipe with all its details”, which works very well with embedded documents in MongoDB.

The document model reduces the need for joins that are required in SQL when data is heavily normalized.

On the other hand, PostgreSQL would be a stronger choice if:

I expected a lot of complex analytical queries across many tables.

I needed very strict relational integrity and advanced SQL features.

However, for a typical recipes application where the focus is on storing and retrieving recipes and their details, MongoDB provides a flexible and developer-friendly approach, especially with embedding ingredients and steps directly in the recipe document.
