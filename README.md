# Wosch Software Landing Page

An earlier landing page in Portuguese for Wosch Software, presenting custom software development, services and contact details. The later version is in [wosch-software-website](https://github.com/Woschbrayan/wosch-software-website).

![Home page](docs/home.jpg)

## Stack

HTML, SCSS and JavaScript with GSAP, Swiper and Swup, built on the Ashley theme.

## Run it

```bash
git clone https://github.com/Woschbrayan/Wosch_Software.git
cd Wosch_Software
python3 -m http.server 8000
```

Open http://localhost:8000.

## Structure

| Path | Contents |
|---|---|
| `index.html` | The page |
| `css/`, `scss/` | Compiled styles and their source |
| `js/` | Theme scripts |
| `img/` | Pictures |

## Tests

```bash
node --test
```

The test checks that every local link, picture, script and stylesheet file used by the pages exists. It needs Node.js 22 and no packages. CI runs it on every pull request.
