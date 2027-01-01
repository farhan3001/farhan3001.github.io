# Portfolio

Everything you edit is in `index.html`. Open it in a browser to check a change before pushing.
Search for `=====` to jump between sections.

## Add a project
In the `work` section, paste this after the last `</article>`:

```html
<article class="card project-card reveal">
  <div class="project-body">
    <p class="project-cat">Category · Company</p>
    <h3>Project name</h3>
    <p>One or two sentences on what it does and your part.</p>
    <ul class="tag-list" aria-label="Built with">
      <li>Golang</li>
      <li>PostgreSQL</li>
    </ul>
    <!-- Optional link: delete these 3 lines if there is none -->
    <div class="project-links">
      <a class="link-arrow" href="https://example.com">View project →</a>
    </div>
  </div>
</article>
```

## Add experience or education
In the `<ol class="timeline reveal">` list, paste this where it belongs (newest first):

```html
<li>
  <span class="timeline-date">Jan 2027 — Present</span>
  <h3>Job title or degree</h3>
  <p class="timeline-org">Company or school</p>
  <p>One sentence on what you did.</p>
</li>
```

## Add a skill
Add `<li>Skill name</li>` to the list of the matching category.

## Add a skill category
Paste this inside `<div class="skills-grid">`:

```html
<div class="skill-group reveal">
  <h3>Category name</h3>
  <ul class="skill-list">
    <li>Skill name</li>
  </ul>
</div>
```

## Add a whole section (for example, Personal projects)
1. Paste this before the `CONTACT` comment:

```html
<section class="section" id="side">
  <div class="container">
    <div class="section-head reveal">
      <p class="eyebrow">Earlier builds</p>
      <h2>Personal projects</h2>
    </div>
    <div class="grid grid-3">
      <!-- paste project <article> blocks here -->
    </div>
  </div>
</section>
```

2. Add `<li><a href="#side">Projects</a></li>` to the menu (`nav-list`).

Add the class `section-alt` next to `section` for the shaded background.

## Other edits
- **Photo:** replace `images/pic00.png` with a new file of the same name.
- **Intro and stats:** look for the `INTRO` and `STATS` comments. Update the years and company count yourself.
- **Images:** put new files in `images/`. File names are case-sensitive on GitHub Pages.
