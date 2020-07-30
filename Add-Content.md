## Set up

By default, the theme will look for pages, posts, and images in the `/content` directory of your site. When you installed the theme, you should have created the following directories (or configured a different content path in your `gatsby-config.js` theme options).

- `/content/images` — Images that can be queried throughout your site or referenced in MDX files.
- `/content/pages` — Additional MDX pages for your site (e.g. "About", "Contact", etc). You should manually link to these pages within your site, such as in the Header Menu.
- `/content/posts` — MDX posts for your site's blog. The three most recent posts will appear on the homepage. All blog posts will be listed in your site's Blog page.

To customize or override the default slides on the homepage, you'll need to shadow the slides data by creating this file in your site:
`/src/@shetharp/gatsby-theme-polaroid/data/slides.tsx`

- You can copy/referece the contents from the Polaroid Demo site's [`slides.tsx`](https://github.com/shetharp/gatsby-theme-polaroid/blob/master/demo/src/%40shetharp/gatsby-theme-polaroid/data/slides.tsx) file to get started
- Typically, you will want to make use of the **Slide** component. You can pass it props for title, description, button, overlay color, etc.
- You should include the **SlideBlog** component if you'd like to include a list of recent blog posts in your homepage

## Add a new slide to the homepage

1. Add a **Slide** component to your theme's `/src/@shetharp/gatsby-theme-polaroid/data/slides.tsx` file.
   - You can also split individual slides into their own file and import them here.
2. Give this slide a unique `id` prop. Edit any other props as needed.
3. Add a new background image inside `/content/images`
   - If you have lots of images in your site, you could consider creating a directory specifically for slide images such as `/content/images/slides`
4. Query for the image using the `slideImageFragment` by specifying the path from inside `/content/images`
5. Pass the responsive image data using the `fluid` prop

```tsx
const Slides: React.FC<SlidesProps> = (props) => {
  const slideImages = useStaticQuery(graphql`
    query {
      imgIntro: file(relativePath: { eq: "polaroid-bg-textured.jpg" }) {
        ...slideImageFragment
      }
    }
  `);

  return (
    <Slide
      id="intro"
      title="Smile for the camera! And say hello to Polaroid."
      description={
        <React.Fragment>
          Polaroid is a <em>photography-focused</em> Gatsby theme.
        </React.Fragment>
      }
      fluid={slideImages.imgIntro.childImageSharp.fluid}
    />
  );
};
export default Slides;
```

## Add a new blog post

1. Create a new folder inside `/content/posts`
2. Create a new `index.mdx` file
3. Add images to the post's folder that you want to reference in your blog post
4. Add the frontmatter to your post's file.
   - Provide a `title` and `date`. The date must be in the format `YYYY-MM-DD`.
   - (Optional) Provide a very short `description` for your post. If no description is provided, an excerpt of the blog post will be used.
   - (Optional) List any `tags` that apply to your post
   - (Optional) Reference an image as your post's `banner` in the frontmatter. This banner image is used as your blog post's social image. If no banner is provided, the default siteImage (from siteMetadata) is used.
   - (Optional) Add a `slug` to the frontmatter to use a custom slug, e.g. `slug: "/my-slug"`
5. Write your content below the frontmatter

```mdx
---
title: Introduction to "Defence against the Dark Arts"
date: 2019-11-07
description: Defence Against the Dark Arts (abbreviated as DADA) is a subject taught at Hogwarts School of Witchcraft and Wizardry and Ilvermorny School of Witchcraft and Wizardry.
tags:
  - Tutorial
  - Dark Arts
banner: ./defence-against-the-dark-arts.jpg
---

Blog post content goes here...
```

## Add a new page

1. Create a new folder inside `/content/pages`
2. Create a new `index.mdx` file
3. Add the frontmatter to your page's file.
   - Provide a `title` and `slug`
4. Optionally add files/images to the folder you want to reference from the page
5. Write your content below the frontmatter

```mdx
---
title: About
slug: "/about"
---

Page content goes here...
```