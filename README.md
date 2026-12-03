# Software Supply Chain Security Series website

[The website for the Software Supply Chain Security Series](https://software-supply-chain-security-series.github.io/), a series of the
[Joint Development Foundation](https://jointdevelopment.org/). The series
publishes standards for widely used software supply chain security
technologies.

It is a plain static site with no build step: `index.html`, `styles.css`, and
logos in `assets/logos/`. It is served with GitHub Pages.

## Preview locally

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

## Adding a project

1. Put the project's logo in `assets/logos/` (SVG preferred).
2. In `index.html`, copy one `<article class="card">` block in the Projects
   section and update the logo, name, blurb, and "Learn More" link.
3. If the project has no logo yet, use the placeholder pattern from the DSSE
   card.

## Contact

Reach the steering committee in the `#software-supply-chain-security-series`
channel on the [OpenSSF Slack](https://slack.openssf.org/).
