Welcome to the smart_learning wiki!

# Introduction
This wiki provides a central location for the team to gain insights on the project, its progress and technical components, to provide a clear understanding of the operations of the project.

## Table of contents
1. Initial brief
2. Tailwind CSS cheat-sheet

# Initial brief 
Because the application documentation is in the developmental phase, this document needs to be updated as the project grows. For now to get everyone up to speed with tailwind CSS styling this document serves as a cheat-sheet for quick and easy reference when building the project.

# Tailwind CSS cheat-sheet
Example of style implementation:

```
<View className="flex items-center justify-center">
  <Text className="text-blue-400"> Hello World </Text>
</View>
```

When styling your components e.g `<View></View>` you need to specify a `className` property, where you will define your tailwind CSS classes to shape your components.

This cheat-sheet is expressed in the format of tailwindcss class - CSS equivalent 
e.g `block`(tailwind) - `display: block`(css)

### Display
These classes define your component visibility 
Display

* `block – display: block` /n
  _(The element takes up the full width available.)_
* `inline-block – display: inline-block`
  _(The element takes up only as much space as needed, but allows other elements next to it.)_
* `inline – display: inline` /n
  _(The element only takes up the space of its content, allowing other elements beside it.)_
* `flex – display: flex`
  _(The element becomes a flexible container for its children, aligning them in rows or columns.)_
* `inline-flex – display: inline-flex`
  _(Like flex, but allows other elements next to it.)_
* `grid – display: grid`
  _(Turns the element into a grid container, which allows placing children in rows and columns.)_
* `hidden – display: none`
  _(Makes the element invisible and removes it from the layout.)_

## Flexbox
These classes define the layout of your components (Flexbox is a one-dimensional layout method for arranging items in rows or columns)

* `flex-row – flex-direction: row`
  _(Items inside are arranged in a row, left to right.)_
* `flex-col – flex-direction: column`
  _(Items inside are arranged in a column, top to bottom.)_
* justify-center – justify-content: center
  _(Items are centered horizontally.)_
* `justify-between – justify-content: space-between`
  _(Items are spread out with space between them.)_
* `justify-end – justify-content: flex-end`
  _(Items are pushed to the right side.)_
* `items-center – align-items: center`
  _(Items are centered vertically.)_
* `items-start – align-items: flex-start`
  _(Items are aligned at the top.)_
* `self-start – align-self: flex-start`
  _(This item is aligned at the top, different from others.)_
* `flex-wrap – flex-wrap: wrap`
  _(Items wrap onto the next line if they don't fit.)_
* `flex-1 – flex-grow: 1`
  _(The item grows to take up all available space.)_
 

