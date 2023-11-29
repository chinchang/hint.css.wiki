# Changelog

### [v3.0.0](https://github.com/chinchang/hint.css/releases/tag/v3.0.0) (Nov 29th 2023)
- New class added for `fit` size - `hint--git`. This makes tooltip same size as the element. #198 by @aurium
- `hint--bounce` gives a more natural bounce now.
- [dev] Switched from `node-sass` to `sass` package. 

#### Breaking changes ⚠️
- Tooltip text now renders in 1rem font size. Earlier 12px was bad for accessibility.
- Tooltips with `hint--rounded` have rounded arrows too along with rounded body.


### [v2.6.0](https://github.com/chinchang/hint.css/releases/tag/v2.6.0) (Apr 27th 2019)
- New class added to remove shadows. #171 #162

### [v2.5.1](https://github.com/chinchang/hint.css/releases/tag/v2.5.1) (Nov 17th 2018)
- [dev] Fix `top-level & selector`. No change in dist files. error. #170 #145

### [v2.5.0](https://github.com/chinchang/hint.css/releases/tag/v2.5.0) (Apr 23rd 2017)
- Make transition duration a configurable variable. [#163](https://github.com/chinchang/hint.css/pull/163). Thanks [@crabbly](https://github.com/crabbly)
- Fix license in source files [#161](https://github.com/chinchang/hint.css/issues/161)

### [v2.4.1](https://github.com/chinchang/hint.css/releases/tag/v2.4.1) (Nov 8th 2016)
- Add `main` key in package.json to make it work with webpack and other loaders. [#157](https://github.com/chinchang/hint.css/pull/157). Thanks [@th3fallen](https://github.com/th3fallen)

### [v2.4.0](https://github.com/chinchang/hint.css/releases/tag/v2.4.0) (Sept 17th 2016)
- [Commercial license](https://github.com/chinchang/hint.css/blob/master/LICENSE.md) added for using in commercial applications. Still free for personal apps.

### [v2.3.2](https://github.com/chinchang/hint.css/releases/tag/v2.3.2) (July 28th 2016)
- Prevent long words from overflowing out of tooltip in case of sized tooltips. PR [147](https://github.com/chinchang/hint.css/pull/147). Thanks [@shadowhand](https://github.com/shadowhand)

### [v2.3.1](https://github.com/chinchang/hint.css/releases/tag/v2.3.1) (June 5th 2016)
- Minor bugfix of tooltips moving (just moving, not showing) on focus.

### [v2.3.0](https://github.com/chinchang/hint.css/releases/tag/v2.3.0) (May 21st 2016)
- Support Accessibility with `aria-label` attributes (Still supports `data-hint` attribute). Fixes [#81](https://github.com/chinchang/hint.css/issues/81). PR [#137](https://github.com/chinchang/hint.css/pull/137). Thanks [jdan](https://github.com/jdan) & [tfoxy](https://github.com/tfoxy).

### [v2.2.1](https://github.com/chinchang/hint.css/releases/tag/v2.2.1) (Mar 26th 2016)
- Fix the tooltip arrow alignment. The arrow now shows exactly middle aligned with the content. [#135](https://github.com/chinchang/hint.css/issues/135)
- Fix the 1px white space between tooltip body and arrow during animation.

### [v2.2.0](https://github.com/chinchang/hint.css/releases/tag/v2.2.0) (Mar 8th 2016)
- Hint.css now supports 3 size variations - small, medium, large using classes `hint--small`, `hint--medium`, `hint--large`.
- [dev] The projects includes a *editorconfig* now.

### [v2.1.0](https://github.com/chinchang/hint.css/releases/tag/v2.1.0) (Feb 15th 2016)
- Font family now explicitly set on tooltips and is configurable as sass variable Thanks [@mattconvente](https://github.com/mattconvente).
- All SASS variables are prefixed with `hint` to avoid name conflicts with your projects. [#117](https://github.com/chinchang/hint.css/pull/117)
- Add missing `!default` on remaining variables. [#119](https://github.com/chinchang/hint.css/pull/119)
- Hint.css is now compatible with CSS import tools like `npm-css` etx. [#103](https://github.com/chinchang/hint.css/pull/103)
- The project is now on [Gitter](https://gitter.im/chinchang/hint.css). Come say hi! :)

### [v2.0.0](https://github.com/chinchang/hint.css/releases/tag/v2.0.0) (Jan 25st 2016)
- More positioning classes. You can now position your tooltips using `hint--top`, `hint--top-left`, `hint--top-right`, `hint--bottom`, `hint--bottom-left`, `hint--bottom-right`, `hint--left`, `hint--right`. #94
- Fixes bug of tooltips showing on clicked buttons #63
- [dev] Better build system.

### [v1.3.6](https://github.com/chinchang/hint.css/releases/tag/v1.3.6) (Oct 31st 2015)
- Tooltips don't show now when `data-hint` attribute is blank. Thanks [@s12chung](https://github.com/s12chung).

### [v1.3.5](https://github.com/chinchang/hint.css/releases/tag/v1.3.5) (Jun 16th 2015)
- Documentation changes only.

### [v1.3.4](https://github.com/chinchang/hint.css/releases/tag/v1.3.4) (Feb 28th 2015)
- Add the missing shadows back to `hint.css`. If your using `hint.css` file from version 1.3.3, you should upgrade to 1.3.4 to get nice shadows in your tooltips.


### [v1.3.3](https://github.com/chinchang/hint.css/releases/tag/v1.3.3) (July 6th 2014)
- Generate a new build with only functional bits and no visual/theme enhancements. Use `hint.base.css` if you want to handle theming on your side. Modifiers available in base build: position (`hint--top`, `hint--left` etc), always showing tooltip (`hint--always`). 
- Update user list. Add inkpen.in again :)
- [ **dev** ] Separate out theme/visual styles into a separate file called `_hint-theme.scss`. ([0f91eaa5](https://github.com/chinchang/hint.css/commit/0f91eaa59ffa9cdfb2fef7762d5491a1f8b74ecf))

### [v1.3.2](https://github.com/chinchang/hint.css/releases/tag/v1.3.2) (May 18th 2014)
- Add new modifier class for disabling animations: `hint--no-animate`. ([757e50ed](https://github.com/chinchang/hint.css/commit/757e50ed48e37cadfde1533256f8b147d6d9facc))
- Tooltips now show after some delay to avoid flickers while moving mouse quickly over them. ([f7d3eb4f](https://github.com/chinchang/hint.css/commit/f7d3eb4f6547d08a77cdc6b2cd31c41b3544a15b))
- [ **dev** ] Minor code refactor.
- Update user list. Add tradus.com :)

### v1.3.1 (November 23th 2013)
- [ **dev** ] Make class name prefix as separate variable. Dont like `hint--`, change it! #58 (Thanks [katgironpe](https://github.com/katgironpe))
- [ **dev** ] Move font size, line height and paddings as separate variables. Make your own variations.
- [ **dev** ] Include `src` folder in bower package. #45 (Thanks [nixme](https://github.com/nixme))
- [ **dev** ] Add component.json for component package manager. #33 (Thanks [jstarry](https://github.com/jstarry))
- [ **dev** ] Fixed Grunt watch task.
- [ **dev** ] Fixed project link. #44

### v1.3.0 (August 5th 2013)
- Add new bounce transition effect using `hint--bounce`.
- Show tooltips on focus state also.
- Add documentation on ways to get **hint.css** into your project.
- Update user list.
- [ **dev** ] Update to grunt 0.4.1. (Thanks [paazmaya](https://github.com/paazmaya))
- [ **dev** ] Move `z-index` as separate variable.
- [ **dev** ] Fix issues with parenthesis in latest SASS version. (Thanks [MoOx](https://github.com/MoOx))
- [ **dev** ] Replace `grunt-sass` with `grunt-contrib-sass`.

### v1.2.2 (June 1st 2013)
- Fix for tooltips not working on Chrome 27

### v1.2.1 (March 24th 2013)
- Fixes for basic support for IE & Opera. (Thanks [thejameskyle](https://github.com/thejameskyle))
- We now have a **Who's using it** section :)

### v1.2.0 (March 4th 2013)
- `hint` class no more required on element. (Thanks [nathggns](https://github.com/nathggns))
- [ **dev** ] Variables are now initialized with `!default` making them easy to override. (Thanks [MoOx](https://github.com/MoOx)) 
- [ **dev** ] Add some more points to [contributing guidelines](https://github.com/chinchang/hint.css/blob/master/CONTRIBUTING.md).
- Typo fixes in links and descriptions.

### v1.1.1 (February 24th 2013)
- Slide 'n' Fadein transition now works on IE10 also. (Thanks [nDmitry](https://github.com/nDmitry))
- Add contributing guidelines. [Read here](https://github.com/chinchang/hint.css/blob/master/CONTRIBUTING.md). 
- Fix indentation in some files. Converted spaces to tabs.
- Add sublime project files to gitignore.

### v1.1.0 (February 20th 2013)
- Add rounded corner modifier. Use with `hint--rounded` class.
- Replace old SASS include syntax with SCSS `@include`. (Thanks [nDmitry](https://github.com/nDmitry) for pointing out)
- Add blog post link in README

### v1.0.1 (February 18th 2013)
- Add Changelog link to README

### v1.0.0 (February 4th 2013)
- Initial release
- Supports position, color types and fixed tooltips