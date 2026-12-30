+++
title = "Annexe B - Composantes Material UI"
weight = 2
+++

Suivez la page suivante pour une barre de statut:

https://mui.com/material-ui/react-app-bar/

## Installation

```bash
npm install @mui/material
npm install @mui/icons-material
npm i @emotion/react @emotion/styled
```

## Icons

Exemple d'utilisation d'un Icon

```jsx
import PowerSettingsNewIcon from '@mui/icons-material/PowerSettingsNew';

<PowerSettingsNewIcon />
```

Recherche dans la liste: https://mui.com/material-ui/material-icons/

## Gestion des éléments en Grid

Les Grid dans Material UI sont responsive UI. Ils s'adaptent à votre grosseur d'écran (xs, md, lg, etc.).

```jsx
import Grid from '@mui/material/Grid';
import Paper from '@mui/material/Paper';

<Grid container spacing={2}>
  <Grid size={{ xs: 12, sm: 6, md: 4 }}>
    <Paper>Box 1</Paper>
  </Grid>
  <Grid size={{ xs: 12, sm: 6, md: 4 }}>
    <Paper>Box 2</Paper>
  </Grid>
  <Grid size={{ xs: 12, sm: 12, md: 4 }}>
    <Paper>Box 3</Paper>
  </Grid>
</Grid>
```

- `xs: 12` : prend toute la largeur sur petits écrans.
- `sm: 6` : prend la moitié sur écrans moyens.
- `md: 4` : prend un tiers sur grands écrans.

{{% notice style="warning" title="Ancienne syntaxe" %}}
Avec la version actuelle de Material UI (v9), les tailles se passent avec la prop `size`. L'ancienne syntaxe `<Grid item xs={12} sm={6} md={4}>` ne fonctionne plus.
{{% /notice %}}

https://mui.com/material-ui/react-grid/
