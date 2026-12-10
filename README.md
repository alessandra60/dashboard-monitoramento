# Smart Field Monitoring Dashboard

A front-end study project that monitors simulated field devices on an interactive map.

## 🔗 [Live demo](https://alessandra60.github.io/dashboard-monitoramento/)

![Dashboard showing a map of devices, status cards, device list and temperature chart](screenshot.png)

## Features
- Interactive map of Toronto with device locations
- Simulated data updated every 2 seconds
- Visual alerts that explain the reason (high temperature or low battery)
- Temperature chart
- Filters by device status
- Tablet-friendly layout

## Accessibility
- Pause and resume button for auto-updating content
- Selected filters and devices announced with `aria-pressed`
- Text description for the chart
- Visible keyboard focus
- Automated check with axe: no violations found

## Built with
HTML, CSS, JavaScript and Leaflet

## Next steps
- Migrate to React and TypeScript
- Add automated tests
- Add real offline support

## About
First version built with the help of AI (Claude). I am using it to learn and improve the project step by step.
