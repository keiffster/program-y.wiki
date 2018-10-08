```yaml
  storage:
      entities:
          users: sql
          linked_accounts: sql
          links: sql

          categories: sql
          errors: sql
          duplicates: sql
          learnf: sql
          conversations:   sql

          maps: sql
          sets: sql
          rdf: sql

          denormal: sql
          normal: sql
          gender: sql
          person: sql
          person2: sql
          regex_templates: sql

          properties: sql
          variables: sql

          twitter: sql

          spelling_corpus: sql
          license_keys: sql

          template_nodes: sql
          pattern_nodes: sql

          binaries: sql
          braintree: sql

          preprocessors: sql
          postprocessors: sql

          usergroups: sql

      stores:
          sql:
              type:   sql
              config:
                  url: mysql+pymysql://root:password123@localhost:32773/programy
                  echo: false
                  encoding: utf-8
                  create_db: false
                  drop_all_first: false

```