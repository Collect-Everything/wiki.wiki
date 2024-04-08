# Migrations

## Créer un nouveau fichier de migration

```
npx sequelize-cli migration:generate --name "migration_name"

```

## Dans le fichier de migration

```
"use strict";

module.exports = {
  up: async (queryInterface, Sequelize) => {
    await queryInterface.addColumn("table_name", "new_field_name", {
      type: Sequelize."type,
      allowNull: true;
    });
  },
};

```

## Lancer la migration
```
yarn migrate
```