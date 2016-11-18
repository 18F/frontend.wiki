# 2016 responses
This is a writeup of the [front end questionnaire](https://docs.google.com/a/gsa.gov/forms/d/e/1FAIpQLSf0ZZKkD_3aF0xqi57yrYP9U3R4PFMdr2pz69VlNMhLJz0jhQ/viewform) sent out in early 2016, which only received six responses.

### HTML
1. **Principles:** _Everyone_ mentioned "semantic markup" and "accessibility" as general principles to follow. 🎉 
1. **Preprocessors:** Markdown (4/6 responses) was the most popular HTML "preprocessor".
1. **Whitespace**: 2 spaces (4) were more popular than 4 spaces or tabs (1 apiece).

### CSS
1. **Principles:** modularity was mentioned in 5/6 responses.
1. **Naming conventions:** BEM was the most popular (3/6), with SMACSS and OOCSS each getting one mention.
  * **Deviations:** "modified BEM"; "overly specific selectors";
1. **Preprocessor:** Sass all the way! 💯 
1. **Guidelines:** Two mentioned [sass-guidelin.es](http://sass-guidelin.es)
1. **Normalize/reset:** normalize (3/6); reset (1); one mention of `box-sizing: border-box`
1. **Techniques:** (this question was probably poorly worded, because nobody responded)
1. **Frameworks:** USWDS (2) or Bourbon + Neat (2); Bootstrap (2); Foundation (1)
  1. **Deviations:** (not many)
1. **Post-processors:** autoprefixer (3/6)
1. **Do you follow any particular CSS spacing and commenting conventions?** There were no outstanding responses here, except maybe that 2/6 mentioned indenting with 2 spaces specifically.

### JavaScript
1. **Libraries:** D3 + jQuery or Lodash/Underscore (5/6) was a popular combo
1. **General references:** official React, Backbone, and other documentation
1. **Style conventions:** no two respondents answered the same here, but the responses were interesting:
  * "[Standard](http://standardjs.com/rules.html) in my personal work, [18F style lint](https://github.com/18F/stylelint-rules) for professional work"
  * "some Crockford stuff"
  * "I follow a combination of the WordPress JS style conventions and the jQuery style conventions"
1. **Patterns:** no two respondents provided the same answer; I think the question was overly broad.
1. **Polyfills:** primarily future-compatible tech like Promises, Fetch, and Babel for ES6 language-level features
1. **General principles:** Use a linter! Minimize dependencies; clarity, modularity.
1. **Frameworks:** React (4) and Backbone (3) were the most popular.
1. **Task runner:** npm scripts (3); Gulp/Grunt and/or `./go` script (2)
1. **Dependency management:** npm + browserify/webpack (4); bower (1); CDN (1 🚨 )
1. **Generally, which types of third-party scripts do you depend on?** 
  * animation (4)
  * graphics/visualization (4)
  * AJAX (3)
  * DOM manipulation (3)
  * forms/validation (2)
  * polyfills (1)

### Workflow
1. **Version control:** gitflow(-ish) (5/6); feature branch, WIP PRs (1)
1. **Who's responsible for managing version controlled code?** ¯\\\_(ツ)_/¯ (this was poorly worded)

### Compatibility
1. **Which browsers are you optimizing for?** This was one of the more interesting questions because the answers varied so much:
  * "You have to look at your users and support users not browsers. [...] I look forward to going IE 10 and up."
  * A variation of "Chrome, then Firefox, and maybe Safari" or "Chrome, Safari, and maybe FIrefox"
  * "Easiest selector: [caniuse/flexbox](http://caniuse.com/#search=flexbox)" [Ed: leaves IE<11 in the cold!]
  * Tiered browser "support levels":
    1. **IE9, Chrome** - high priority
    1. **FF, Opera, Safari, IE10, IE11** - low priority
    1. **IE 6-8, all mobile and tablet browsers** - not resolved
1. **Which devices are you optimizing for?** This was also all over the place, with no obvious winner other than some two mentions of responsive/mobile first.

### Documentation
1. **Are you using any pattern library tools to document your front-end architecture?** 5/6 said no; the other was USWDS, which _is_ a form of documentation
1. **Where does your documentation live?**
  * 2/6 used github URLs; the other was USWDS; 3 responded "n/a" or not at all
1. **Who is responsible for maintaining and governing the documentation?** 4/6 respondents essentially said "everybody", and one of them added that:

  > the PM should is ultimately in charge of managing documentation

  This is probably something for us to discuss as a group: Should we incorporate front end documentation in our agile process(es) to the extent that, say, out-of-date docs could be considered blockers?

1. **What happens when the guidelines are updated?** (this question was poorly worded)
1. **Do you have any conventions for HTML commenting?** Respondents were split on whether HTML comments were useful:
* "Good semantic HTML and code organization probably doesn't need much commenting. Comments are smells to be avoided/removed by cleaning up the representation."
  * "If you have large chunks you want to break up, it might be good to define a BEGIN and END comments."
  * "I try to avoid html commenting. I'm not sure if this is a best practice or not, but I find that it leaves my page less cluttered. The hope is that the code will document itself. "

