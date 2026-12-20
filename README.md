# awesome-strapi

Strapi resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [docs.strapi.io](https://docs.strapi.io/)
- [strapi/strapi](https://github.com/strapi/strapi)
- [market.strapi.io](https://market.strapi.io/)
- [strapi.io/integrations](https://strapi.io/integrations)

## Practical comparison

Create a public article collection with an author relation. Check draft visibility and returned fields before publishing.

Compare REST and GraphQL response sizes for a nested article view.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
