# Controller et Router

La liste des routes accessible dans la gateway des administrateurs se situe dans le fichier `admin-gateway/src/lib.router.ts`.

Il existe deux types de routes : 
- le premier type `baseApiRouter.use("/admins", adminsRouter);` comprend deux paramètres, la route vers laquelle rediriger et le router qui va se charger de cette redirection.
- le second type `baseApiRouter.use("/company-users", [isLogged], companyUsersRouter);` comprend trois paramètres, dont la fonction isLogged qui va regarder si l'appel dispose d'un token valide pour pouvoir ensuite accéder au service.


# Features

Il est important de créer un dossier features pour chaque type d'entitées traitées par la gateway. Ainsi on aura dans le dossier `nom de l'entité` du dossier feature, deux fichiers :

- Le fichier d'entité controller :
 ```ts
import { GatewayCrudController } from "@ce/server-core";

class CompanyUsersCtrl extends GatewayCrudController {
  constructor() {
    super(
      {
        service: "COMPANY_USERS",
      },
      "company_users",
    );
  }
}

export const companyUsersCtrl = new CompanyUsersCtrl();
```
- Le fichier d'entité router
```ts
import { CrudRouter } from "@ce/server-core";
import { companyUsersCtrl } from "./company-users.controller";
import { TCompanyUser } from "@ce/shared-core";

class CompanyUsersRouter extends CrudRouter<TCompanyUser> {
  constructor() {
    super({
      ctrl: companyUsersCtrl,
    });
  }

  protected addRoutesBeforeCrud() {}
}

export const companyUsersRouter = new CompanyUsersRouter().router;
```

Par défaut, grâce à l'héritage de la classe générique CrudRouter, le controller et le router permettent de réaliser des opérations de CRUD sur l'entité en question. Il est aussi possible d'ajouter des routes customs pour des opérations particulières.