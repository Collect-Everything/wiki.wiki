Plusieurs swagger, un par gateway, ont été créé. Ces Swagger permettent de voir l'ensemble des routes qu'il est possible d'appeler, ainsi que les paramètres nécessaire.

## Accéder aux Swaggers :
- Admin : [http://localhost:3100/api-docs](http://localhost:3100/api-docs)
- Showcase : [http://localhost:3101/api-docs](http://localhost:3101/api-docs)
- Store : [http://localhost:3102/api-docs](http://localhost:3102/api-docs)

## Ajouter des routes au swagger
Dans la gateway où vous souhaiter ajouter de la documentation, placé vous dans le dossier `src/feature/{entités}/{entités}.controller.ts`.

Puis au dessus de chaque méthode, en commentaire et en respectant la documentation de Swagger OpenApi 3 (https://swagger.io/docs/specification/about/).

Pour voir un tutoriel sur la mise en place de swagger-jsdoc et swagger-ui-express : [https://dev.to/kabartolo/how-to-document-an-express-api-with-swagger-ui-and-jsdoc-50do](https://dev.to/kabartolo/how-to-document-an-express-api-with-swagger-ui-and-jsdoc-50do)

Exemple de documentation :
```ts
  /**
   * @swagger
   * /products/{id}:
   *   get:
   *     summary: Retrieve Product from given ID
   *     tags:
   *       - Product
   */
  getOneProduct: RequestHandler = (req, res) =>
    ctrlWrapper(this.getIdentifier("getOneProduct"), res, async () => {
      const { id } = req.params;
      if (!id) {
        throw errorBuilder.badRequest();
      }
      const { data } = await this.fetcher.get(`/products/${id}`);
      return data;
    });
```