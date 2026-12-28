+++
title = "Annexe B - Composantes Material UI"
weight = 2
+++

Suivez la page suivante pour une bar de status:

https://mui.com/material-ui/react-app-bar/

# Installation

    npm install @mui/material

    npm install @mui/icons-material

    npm i @emotion/react @emotion/styled


# Icons

Exemple d'utilisation d'un Icon

    import PowerSettingsNewIcon from '@mui/icons-material/PowerSettingsNew';

    <PowerSettingsNewIcon />


Recherche dans la liste: https://mui.com/material-ui/material-icons/
    
# Gestion des éléments en Grid

Les Grid dans material UI sont responsive UI. Ils s'adaptent à votre grosseur d'écran (xs,md,lg, etc.).

    <Grid container spacing={2}>
      <Grid item xs={12} sm={6} md={4}>
        <Paper>Box 1</Paper>
      </Grid>
      <Grid item xs={12} sm={6} md={4}>
        <Paper>Box 2</Paper>
      </Grid>
      <Grid item xs={12} sm={12} md={4}>
        <Paper>Box 3</Paper>
      </Grid>
    </Grid>

xs={12} : prend toute la largeur sur petits écrans.
sm={6} : prend la moitié sur écrans moyens.
md={4} : prend un tiers sur grands écrans.


https://mui.com/material-ui/react-grid2/
