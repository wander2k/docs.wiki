More complete information on the strategy and differences between Inter-Unity and RAMS [can be found in here](http://cl.ly/1t082y1E3Z13).

Linting Rules: below are all the conventions we follow and enforce, with examples of correct usage

More documentation at: [https://github.com/causes/scss-lint/blob/master/lib/scss_lint/linter/README.md](https://github.com/causes/scss-lint/blob/master/lib/scss_lint/linter/README.md)

## General Rules

- Functions, mixins, and variables should be hyphenated lowercase, no under_scores or camelCase
- Use IDs only for elements that appear strictly once per page
- Generally avoid using IDs if a class can serve the same purpose, as they are more modular
- Always follow a property value with a semicolon, even if it's the last property within a selector
- Do NOT use any vendor prefixes. They will be generated automatically for you
- Do not use html tags in front of specific selectors (e.g. use `.container` rather than `div.container`)
- Avoid using `!important` if at all possible
- If you do use `!important`, there must be a space between the property value and the !
- Don't duplicate properties within a single selector
- Don't leave selectors empty if you remove all the styles
- Always follow a property value with a semicolon, even if it's the last property within a selector
- As with all files committed to git, there should be an empty line at the bottom of every .scss sheet

## Variables

- Vars are namespaced as $[property]-[specifier]-[location or class identifier] (e.g. $color-bg-header, $border-bottom-header, $height-min-modal)
- The only allowed values right now are as follows: $border, $box-shadow, $breakpoint, $color, $color-bg, $color-icon, $cols, $font-family, $gradient, $gutter, $height, $height-min, $height-max, $icon-size, $letter-spacing, $margin, $opacity, $padding, $position, $separator, $size, $speed, $unit-base, $vertical-rhythm, $width, $width-min, $width-max, $z-index

## SCSS Grid System

- 24 columns
- use `respond-to` mixin for breakpoints & responsive design
- mobile first, always!
- the grid-col-width mixin is in _utils.scss in mp-bower-assets and should be used to define layout on the grid

```scss
@mixin respond-to($val-px, $condition: min-width, $media: screen)

# examples

@include respond-to( 960 ) {

}

@include respond-to( 960, max-width ) {

}

@include respond-to( 960, min-width, print ) {

}

@include respond-to( $breakpoint-desktop ) {
    @include grid-col-width( 4, 12, $last-in-row:true, $nested: true );
}
```

## Spacing and Nesting

- Indent with single tabs, not spaces
- There should be two line breaks between selectors
- There should be one line break between nested selectors with no styles applied to the parent selector
- There should be two line breaks between properties applying to a selector and subsequent nested selectors
- There should be two line breaks between properties applying to a selector and that selector's media queries, with media queries coming before nested selectors
- Each selector should get its own line, and each property should also get its own line
- There should be a single space between the selector and the open bracket, and a single space after the property colon
- There should be a space between math operators (e.g. +, -, /, *)
- There should be one line break between closing brackets
- Do not nest selectors more than five levels deep (eventually we hope to refine this to three levels deep)

```scss
.element-1,
.element-2,
.element-3 .element-3-child {
    box-sizing: border-box;
    position: relative;
    z-index: $z-low;
  
    @include respond-to( 960 ) {
        display: none;
    }
     
    .element-title {
        font-weight: bold;
    }

    .element-body {
        .element-iframe {
            margin: $margin-m;
        }
    }
}
  
.element-4 {
    display: inline-block;
    z-index: $z-low + 1;
}
```

## Declaration Order

- @extend rules should come first within a selector
- @include rules should come next
- Properties applying directly to that selector come next
- Media queries applying directly to that selector come next, after two line breaks
- Nested selectors come next, after two line breaks
- Psuedo-selectors should come before compound selectors
- Compound selectors should come before descendent selectors

```scss
.some-class {
    @extend %some-placeholder;
    @include some-class();
    float: left;
     
    @include respond-to( $breakpoint-desktop ) {
        float: right;
    }
  
    &:hover {
        text-decoration: underline;
    }
  
    &.another-class {
        min-height: 20rem;
    }
 
    .nested-class {
        @extend .clearfix;
    }
}
```

## Parentheses and Quotes

- Do not put spaces between parentheses and their contents
- Use single quotes rather than double quotes, as there is no distinction in CSS
- Use spaces after each value in comma-separated lists

## Colors

- For any color relating to typography, it should be included in the placeholder using the `palette()` mixin
- If it is not type related, use variables, which should be defined in `_constants.scss` using the `palette()` mixin

## Zeros and Shorthand

- Always use zeros before decimal places
- Do not use trailing zeros after integers
- Do not put units after a value of zero
- If values are meant to be repeated, only write one or two values for properties that accept four values
- Use zero integer rather than 'none' when overriding a border property, otherwise it may not totally override

```scss
.some-class {
    letter-spacing: 0.5rem;
    margin: 3rem 0;
    padding: 0;
    border: 0;
}
```

## URL Format

- URLs should not contain static protocols or domain names

```scss
.pattern {
    background: url('../img/backgrounds/dollar-signs.png') 0 0 repeat;
}

@font-face {
    font-family: 'rad-font';
    src: url('#{$font-path}/rad-font.eot');
    src: url('#{$font-path}/rad-font.eot?#iefix') format('embedded-opentype'),
         url('#{$font-path}/rad-font.woff') format('woff'),
         url('#{$font-path}/rad-font.ttf') format('truetype'),
         url('#{$font-path}/rad-font.svg#rad') format('svg');
    font-weight: normal;
    font-style: normal;
}
```