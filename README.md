# TN-MS Learning Hub

Programming courses and documentation built with [MyST Markdown](https://mystmd.org/).

Repository: [tavninz/tn-ms](https://github.com/tavninz/tn-ms)

## Structure

- `index.md` - site landing page
- `course/index.md` - course catalog
- `course/python/` - Python course (available)
- `course/fastapi/`, `course/postgresql/`, `course/javascript/`, `course/es6/`, `course/reactjs/`, `course/material-ui/` - coming soon

## Local development

```bash
npm install -g mystmd
myst start
```

## Build static HTML

```bash
BASE_URL=/tn-ms myst build --html
```

Output: `_build/html`
