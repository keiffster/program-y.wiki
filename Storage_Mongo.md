```yaml
  storage:
      entities:
          users: mongo
          linked_accounts: mongo
          links: mongo

          categories: mongo
          errors: mongo
          duplicates: mongo
          learnf: mongo
          conversations:   mongo

          maps: mongo
          sets: mongo
          rdf: mongo

          denormal: mongo
          normal: mongo
          gender: mongo
          person: mongo
          person2: mongo
          regex_templates: mongo

          properties: mongo
          variables: mongo

          twitter: mongo

          spelling_corpus: mongo
          license_keys: mongo

          template_nodes: mongo
          pattern_nodes: mongo

          binaries: mongo
          braintree: mongo

          preprocessors: mongo
          postprocessors: mongo

          usergroups: mongo

      stores:

          mongo:
              type:   mongo
              config:
                  url: mongodb://localhost:32768/
                  database: programy
                  drop_all_first: false
```