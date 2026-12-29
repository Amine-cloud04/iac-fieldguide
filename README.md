# IaC Field Guide

A compact, interactive learning site built from four Infrastructure as Code course sessions. It covers IaC foundations, Terraform configuration, modules and state, and Ansible inventories and playbooks. The original PDF slide decks are included under `materials/` for reference.

## Run locally

Serve this folder over HTTP (the page loads its lesson content from `lessons.html`):

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Publish

This is a static site. GitHub Pages can serve it directly from the repository root or through the included GitHub Actions workflow.
