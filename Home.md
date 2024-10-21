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

* `block – display: block` <br/>
  _(The element takes up the full width available.)_
* `inline-block – display: inline-block` <br/>
  _(The element takes up only as much space as needed, but allows other elements next to it.)_
* `inline – display: inline` <br/>
  _(The element only takes up the space of its content, allowing other elements beside it.)_
* `flex – display: flex` <br/>
  _(The element becomes a flexible container for its children, aligning them in rows or columns.)_
* `inline-flex – display: inline-flex` <br/>
  _(Like flex, but allows other elements next to it.)_
* `grid – display: grid` <br/>
  _(Turns the element into a grid container, which allows placing children in rows and columns.)_
* `hidden – display: none` <br/>
  _(Makes the element invisible and removes it from the layout.)_

## Flexbox
These classes define the layout of your components (Flexbox is a one-dimensional layout method for arranging items in rows or columns)

* `flex-row – flex-direction: row` <br/>
  _(Items inside are arranged in a row, left to right.)_
* `flex-col – flex-direction: column` <br/>
  _(Items inside are arranged in a column, top to bottom.)_
* `justify-center – justify-content: center` <br/>
  _(Items are centered horizontally.)_
* `justify-between – justify-content: space-between` <br/>
  _(Items are spread out with space between them.)_
* `justify-end – justify-content: flex-end` <br/>
  _(Items are pushed to the right side.)_
* `items-center – align-items: center` <br/>
  _(Items are centered vertically.)_
* `items-start – align-items: flex-start` <br/>
  _(Items are aligned at the top.)_
* `self-start – align-self: flex-start` <br/>
  _(This item is aligned at the top, different from others.)_
* `flex-wrap – flex-wrap: wrap` <br/>
  _(Items wrap onto the next line if they don't fit.)_
* `flex-1 – flex-grow: 1` <br/>
  _(The item grows to take up all available space.)_

## Grid
These classes help you create a grid system to easily setup rows and columns

* `grid-cols-3 – 3 equal-width columns` <br/>
  (Creates a grid with 3 equally wide columns.)
* `gap-4 – gap: 1rem` <br/>
  (Adds space between grid items.)

## Spacing
These classes help you provide scaping in and around your components, to adequately allocate space in your application

**Padding:**

* `p-0 – padding: 0` <br/>
  (No space inside the element.)
* `p-4 – padding: 1rem` <br/>
  (Adds 1rem of space inside the element.)
* `px-4 – padding-left: 1rem, padding-right: 1rem` <br/>
  (Adds 1rem of space on the left and right.)
* `py-2 – padding-top: 0.5rem, padding-bottom: 0.5rem` <br/>
  (Adds 0.5rem of space on the top and bottom.)

**Margin:**

* `m-0 – margin: 0` <br/>
  (No space outside the element.)
* `m-4 – margin: 1rem` <br/>
  (Adds 1rem of space outside the element.)
* `mt-4 – margin-top: 1rem` <br/>
  (Adds 1rem of space above the element.)
* `mx-2 – margin-left: 0.5rem, margin-right: 0.5rem` <br/>
  (Adds 0.5rem of space on the left and right.) 
 

## Typography
These classes help you format your text/font elements, format sizing, color, bold, italics.

**Text size:**

* `text-xs – font-size: 0.75rem ` <br/>
  (Extra small text size.)
* `text-sm – font-size: 0.875rem` <br/>
  (Small text size.)
* `text-base – font-size: 1rem` <br/>
  (Normal text size.)
* `text-xl – font-size: 1.25rem` <br/>
  (Large text size.)
* `text-2xl – font-size: 1.5rem` <br/>
  (Extra large text size.)

**Font weight:**

* `font-thin – font-weight: 100` <br/>
  (Very light/thin text.)
* `font-light – font-weight: 300` <br/>
  (Light text.)
* `font-normal – font-weight: 400` <br/>
  (Normal weight text.)
* `font-semibold – font-weight: 600` <br/>
  (Slightly bold text.)
* `font-bold – font-weight: 700` <br/>
  (Bold text.)

**Text alignment:**

* `text-left – text-align: left` <br/>
  (Aligns text to the left.)
* `text-center – text-align: center` <br/>
  (Aligns text to the center.)
* `text-right – text-align: right` <br/>
  (Aligns text to the right.)

**Text color:**

* `text-black – color: black` <br/>
  (Black text color.)
* `text-white – color: white` <br/>
  (White text color.)
* `text-gray-500 – color: #6b7280` <br/>
  (Medium gray text color.)

## Colors
These classes help you set colors for the various elements in your application

**Background color:**

* `bg-white – background-color: white` <br/>
  (White background.)
* `bg-gray-100 – background-color: #f3f4f6` <br/>
  (Very light gray background.)
* `bg-blue-500 – background-color: #3b82f6` <br/>
  (Medium blue background.)
* `bg-red-500 – background-color: #ef4444` <br/>
  (Medium red background.)

**Text color:**

* `text-black – color: black` <br/>
  (Black text color.)
* `text-white – color: white` <br/>
  (White text color.)
* `text-gray-500 – color: #6b7280` <br/>
  (Medium gray text color.)


## Borders
These classes help you define the border of your elements.

**Border width:**

* `border – border-width: 1px` <br/>
  (Thin border around the element.)
* `border-2 – border-width: 2px` <br/>
  (Medium-thickness border.)
* `border-4 – border-width: 4px` <br/>
  (Thick border.)


**Border radius:**

* `rounded-none – border-radius: 0` <br/>
  (No rounded corners.)
* `rounded-sm – border-radius: 0.125rem` <br/>
  (Slightly rounded corners.)
* rounded – border-radius: 0.25rem` <br/>
  (Moderate rounded corners.)
* `rounded-lg – border-radius: 0.5rem` <br/>
  (Large rounded corners.)
* `rounded-full – border-radius: 9999px` <br/>
  (Completely circular or oval corners.)

**Border color:**

* `border-black – border-color: black` <br/>
  (Black border.)
* `border-white – border-color: white` <br/>
  (White border.)
* `border-gray-500 – border-color: #6b7280` <br/>
  (Medium gray border.)

## Sizing
These classes help you define the sizing of your elements, specify how wide or long you want your elements to be in relation to the screen

**Width:**

* `w-1/2 – width: 50%` <br/>
  (Takes up 50% of the available width.)
* `w-full – width: 100%` <br/>
  (Takes up the full width.)
* `w-screen – width: 100vw` <br/>
  (Takes up the full width of the viewport.)

**Height:**

* `h-1/2 – height: 50%` <br/>
  (Takes up 50% of the available height.)
* `h-full – height: 100%` <br/>
  (Takes up the full height.)
* `h-screen – height: 100vh` <br/>
  (Takes up the full height of the viewport.)


## Shadows and Opacity
These classes help you define how visible your elements are as well as specifying the shadows associated with your elements.

**Box shadow:**

* `shadow-sm – small shadow` <br/>
  (Adds a small shadow around the element.)
* `shadow – medium shadow` <br/>
  (Adds a regular shadow.)
* `shadow-lg – large shadow` <br/>
  (Adds a large shadow.)
* `shadow-none – no shadow` <br/>
  (Removes any shadow.)

**Opacity:*

* `opacity-100 – opacity: 1` <br/>
  (Fully visible, no transparency.)
* `opacity-75 – opacity`

