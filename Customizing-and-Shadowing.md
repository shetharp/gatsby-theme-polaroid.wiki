
Please read the guide [Shadowing in Gatsby Themes](https://www.gatsbyjs.org/docs/themes/shadowing/) to understand how to customize the this theme!
In general, you will want to place your files in `/src/@shetharp/gatsby-theme-polaroid/` to shadow or override files.

#### 🚨 Advanced Customizations

You'll find instructions below on how to perform common customizations.

If you need to do more advanced customizations, you may need to shadow the component itself. Creating a directory `/src/@shetharp/gatsby-theme-polaroid/components` if it doesn't exist and shadowing the respective component.

If you are making significant customizations, you may want to consider forking off of this theme. You can do this by following the instructions under the [Start with the Polaroid Workspace](#start-with-the-polaroid-workspace) section.

## Site Metadata

Polaroid uses the following site metadata throughout your website and especially for SEO. If you decide the modify these keys, you should first reflect those changes by shadowing the the `use-site-metadata.ts` and `seo.tsx` files.

| Key               | Example Value                                                                     | Description                                                     |
| ----------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| `siteTitle`       | `Polaroid`                                                                        | Used for the title template on pages other than the index site  |
| `siteTitleAlt`    | `Polaroid @shetharp/gatsby-theme-polaroid`                                        | Default title of the page                                       |
| `siteHeadline`    | `Polaroid Gatsby Theme by Arpit Sheth`                                            | _Not used by default_                                           |
| `siteUrl`         | `https://shetharp.github.io/gatsby-theme-polaroid/`                               | Will be used to generate absolute URLs for og:image etc.        |
| `siteDescription` | `Polaroid is a photography-focused Gatsby theme for building portfolio websites.` | Used for SEO                                                    |
| `siteLanguage`    | `en`                                                                              | Will be set on the `<html />` tag                               |
| `siteImage`       | `/banner.png`                                                                     | Used for og:image and must be placed inside the `static` folder |
| `author`          | `@shetharp`                                                                       | Twitter Handle                                                  |

## Theme Options

Polaroid supports most of the theme options provided by [@lekoarts/gatsby-theme-minimal-blog-core](https://www.gatsbyjs.org/packages/@lekoarts/gatsby-theme-minimal-blog-core/), however there are some differences.

| Key            | Default Value   | Description                                                                                               |
| -------------- | --------------- | --------------------------------------------------------------------------------------------------------- |
| `basePath`     | `/`             | Root url for the theme                                                                                    |
| `blogPath`     | `/blog`         | url for the blog post overview page                                                                       |
| `tagsPath`     | `/tags`         | url for the tags overview page and prefix for tags (e.g. `/tags/my-tag`)                                  |
| `postsPath`    | `content/posts` | Location of posts                                                                                         |
| `pagesPath`    | `content/pages` | Location of additional pages. (Using pages is entirely optional)                                          |
| `mdx`          | `true`          | Configure `gatsby-plugin-mdx` (if your website already is using the plugin pass `false` to turn this off) |
| `formatString` | `DD-MMM-YYYY`   | Configure the date format for Date fields                                                                 |

#### 🚨 Note: `externalLinks` and `navigation` theme options are unsupported

Polaroid ignores these theme options. See the customization options below for modifying the header links.

## Customize the Logo

Because Polaroid supports both light mode and dark mode, we recommend providing two versions of your logo that are suitable for light and dark mode.

1. Create a directory to shadow the theme assets: `/src/@shetharp/gatsby-theme-polaroid/assets/`
2. Add your customized files for the following files:
   - `logo-dark.svg` — Dark version of logo, suitable for light backgrounds. Used in the header by default.
   - `logo-light.svg` — Light version of logo, suitable for Dark backgrounds. Used in the header by default.
   - `logo-icon-dark.svg` — Dark version of logo icon, suitable for light backgrounds. Used in the footer by default.
   - `logo-icon-light.svg` — Light version of logo icon, suitable for dark backgrounds. Used in the footer by default.

## Customize the Header Links

The header has links in two main components:

1. **HeaderNav** — The top header bar that should contain just the most important links
2. **HeaderMenu** — The toggle header menu that can contain as many links as you like!

#### Customize the Header Nav Items

1. Create a directory to shadow the theme data if it doesn't exist yet `/src/@shetharp/gatsby-theme-polaroid/data/`
2. Create a file for `header-nav-items.ts`
3. Provide a list of `headerNavItems`
   - You can configure links to be internal (with a `slug` property) or external (with a `href` property)
   - You can also specify if a link should be visible on mobile, tablet, or laptop
   - I recommend keeping this list short (no more than 5 links)

#### Customize the toggle Header Menu Items

1. Create a directory to shadow the theme data if it doesn't exist yet `/src/@shetharp/gatsby-theme-polaroid/data/`
2. Create a file for `header-menu-items.ts`
3. Provide a list of `headerMenuItems`
   - You can configure links to be internal (with a `slug` property) or external (with a `href` property)
   - You can also specify if a link should be visible on mobile, tablet, or laptop. If a link is already visible in the **HeaderNavItems**, I like to hide it in the **HeaderMenuItems**.

## Customize the Footer

#### Customize the Footer Logo Link

1. Create a directory to shadow the theme data if it doesn't exist yet `/src/@shetharp/gatsby-theme-polaroid/data/`
2. Create a file for `footer-logo-link.ts`
3. Export a default `string` constant that is the `slug` for the page you want the footer logo to link to

#### Customize the Footer Body

1. Create a directory to shadow the theme data if it doesn't exist yet `/src/@shetharp/gatsby-theme-polaroid/data/`
2. Create a file for `footer-body.tsx`
3. Export a default component that contains the content you want in your footer

## Customize Theme UI

If you want to customize the colors, fonts, or other theme styles, you will need to shadow Theme UI.

1. Create a directory to shadow the theme object if it doesn't exist yet `/src/gatsby-plugin-theme-ui`
2. Create a file for `index.ts`
3. I recommend importing the `themePolaroid` theme object and `ThemePolaroid` type definition from `@shetharp/gatsby-theme-polaroid`, as well as `merged` from `theme-ui` to help merge your custom styles with the original.

```ts
import { merge } from "theme-ui";
import { themePolaroid, ThemePolaroid } from "@shetharp/gatsby-theme-polaroid";

/**
 * The theme overrides for this site.
 */
export const themeSite = merge(themePolaroid, {
  colors: {
    primary: themePolaroid.colors.mango.base,
  },
  fontWeights: {
    body: 300,
    bold: 500,
    heading: 500,
  },
});
export default themeSite;
```
