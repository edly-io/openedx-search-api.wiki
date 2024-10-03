# Default Configurations

The following are the default configurations for integrating Meilisearch within the Openedx Search project.

```python
################### Meilisearch Configuration ###################

# The URL for Meilisearch that the backend can utilize. Typically, this points to another Docker container or a Kubernetes service.
MEILISEARCH_URL = "http://localhost:7700"

# The public URL that end users (browsers) can use to access Meilisearch. In a production environment, ensure this is set to HTTPS.
MEILISEARCH_PUBLIC_URL = "http://localhost:7700"

# For multi-tenancy, you can prefix all indexes with a common key (e.g., "sandbox7-") and use a restricted tenant token 
# instead of an API key. This ensures that the Open edX instance can only access indexes with the specified prefix.
# For further information, please refer to: https://www.meilisearch.com/docs/learn/security/tenant_tokens
MEILISEARCH_INDEX_PREFIX = "meilisearch_"

# Meilisearch API keys for accessing the search service
MEILISEARCH_MASTER_API_KEY = "masterKey"

# Specify the search engine driver to use Meilisearch
SEARCH_ENGINE = "django_search_backend.drivers.meilisearch.MeiliSearchEngine"
```

## Rules-Based Tokens

The following are the default index configurations designed to support rules-based tokens:

```python
{
    "user_content": {
        "options": {
            "primaryKey": "id"
        },
        "search_rules": [
            "IS_STAFF: false"
        ],
        "settings": {
            "filterableAttributes": [
                "IS_SUPERUSER",
                "USERNAME",
                "IS_STAFF"
            ]
        },
        "model_class": "auth.User",
        "fields": "__all__"
    },
    "courseware_course_structure": {
        "options": {
            "primaryKey": "item_id"
        },
        "settings": {
            "filterableAttributes": [
                "content_type",
                "course",
                "org"
            ]
        },
        "content_class": "openedx.core.djangoapps.content.content_classes.courseware_search_models.CoursewareContent"
    }
}
```