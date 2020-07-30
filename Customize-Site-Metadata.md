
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
