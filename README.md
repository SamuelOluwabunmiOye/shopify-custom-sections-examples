# Shopify Custom Sections Examples

Simple Online Store 2.0 section examples in Liquid, built to stay fast. Written in plain English for store owners and developers.

A section is a block of a page that you can add, move and edit in the theme editor. Good sections are small, clear and light. This repo shows simple examples you can learn from and adapt.

## What makes a section fast

- Load only the code the section needs
- Use Shopify image filters, so each screen gets the right image size
- Do not lazy load images at the top of the page
- Avoid heavy scripts for simple jobs
- Keep settings simple, so store owners do not get lost

## How to add a section to your theme

Do this on a theme copy, never on the live theme.

1. In Shopify admin, go to **Online Store > Themes**.
2. Duplicate your live theme.
3. On the copy, open the **three dots** menu and tap **Edit code**.
4. Open the **Sections** folder and tap **Add a new section**.
5. Name the file, for example `simple-banner`, and paste the code.
6. Save the file.
7. Open the theme editor on the copy, tap **Add section** and find your section.

Admin screens can change. If a menu looks different, check the Shopify Help Center.

## Example 1: Simple banner

A heading, short text and a button. No images and no JavaScript, so it is very light.

File name: `sections/simple-banner.liquid`

```liquid
<section class="simple-banner" style="background: {{ section.settings.background }};">
  <div class="simple-banner__inner">
    {%- if section.settings.heading != blank -%}
      <h2 class="simple-banner__heading">{{ section.settings.heading | escape }}</h2>
    {%- endif -%}

    {%- if section.settings.text != blank -%}
      <div class="simple-banner__text">{{ section.settings.text }}</div>
    {%- endif -%}

    {%- if section.settings.button_label != blank and section.settings.button_link != blank -%}
      <a class="simple-banner__button" href="{{ section.settings.button_link }}">
        {{ section.settings.button_label | escape }}
      </a>
    {%- endif -%}
  </div>
</section>

{% stylesheet %}
  .simple-banner { padding: 40px 20px; text-align: center; }
  .simple-banner__inner { max-width: 700px; margin: 0 auto; }
  .simple-banner__button { display: inline-block; margin-top: 16px; padding: 12px 24px; border: 1px solid currentColor; }
{% endstylesheet %}

{% schema %}
{
  "name": "Simple banner",
  "settings": [
    { "type": "text", "id": "heading", "label": "Heading", "default": "Your heading" },
    { "type": "richtext", "id": "text", "label": "Text", "default": "<p>Short supporting text.</p>" },
    { "type": "text", "id": "button_label", "label": "Button label" },
    { "type": "url", "id": "button_link", "label": "Button link" },
    { "type": "color", "id": "background", "label": "Background color", "default": "#f4f4f4" }
  ],
  "presets": [
    { "name": "Simple banner" }
  ]
}
{% endschema %}
```

## Example 2: Image with text

An image next to text. The image uses Shopify filters so the browser picks a good size.

File name: `sections/image-with-text-simple.liquid`

```liquid
<section class="image-text">
  <div class="image-text__media">
    {%- if section.settings.image != blank -%}
      {{ section.settings.image
        | image_url: width: 1200
        | image_tag:
          widths: '600, 900, 1200',
          sizes: '(min-width: 750px) 50vw, 100vw',
          loading: 'lazy'
      }}
    {%- endif -%}
  </div>

  <div class="image-text__content">
    {%- if section.settings.heading != blank -%}
      <h2>{{ section.settings.heading | escape }}</h2>
    {%- endif -%}
    {{ section.settings.text }}
  </div>
</section>

{% stylesheet %}
  .image-text { display: grid; gap: 24px; padding: 40px 20px; }
  .image-text img { width: 100%; height: auto; }
  @media (min-width: 750px) {
    .image-text { grid-template-columns: 1fr 1fr; align-items: center; }
  }
{% endstylesheet %}

{% schema %}
{
  "name": "Image with text",
  "settings": [
    { "type": "image_picker", "id": "image", "label": "Image" },
    { "type": "text", "id": "heading", "label": "Heading", "default": "Your heading" },
    { "type": "richtext", "id": "text", "label": "Text", "default": "<p>Short supporting text.</p>" }
  ],
  "presets": [
    { "name": "Image with text" }
  ]
}
{% endschema %}
```

If this section sits at the very top of the page, change `loading: 'lazy'` to `loading: 'eager'` so the main image loads early.

## Tips for clean sections

- Give every section a `presets` entry, or it will not show in **Add section**
- Use clear setting labels in plain words
- Use `| escape` on text settings
- Check that an empty setting does not leave a blank gap
- Test on mobile first
- Keep one job per section

## Test before you publish

1. Preview the section on the theme copy.
2. Check mobile and desktop.
3. Try it with empty settings and with long text.
4. Run PageSpeed Insights before and after.

## Safe workflow

Never edit your live theme first.

1. Duplicate the live theme.
2. Make changes on the copy.
3. Test before and after.
4. Publish only after the store owner approves.

Every theme is different. Shopify can change how sections and settings work, so check each example against your own theme and the Shopify developer docs before you use it.

## Need a custom section?

I build and fix Shopify sections on a theme copy, so your live store stays safe.

Message me on Upwork with your store link:
https://www.upwork.com/freelancers/~0146d6116bf5ce755f
