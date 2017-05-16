## Example configuration for the "Taxonomies" field

You may copy and paste the following into the `Taxonomies` field in the Pollux settings.

```yaml
project_type:

  # [required] The names of the post types to associate the taxonomy with
  post_types:
    - gallery
    - post

  # [required] This is the Singular name of the Post Type, used to generate correct labels
  single: Project

  # [required] This is the Plural name of the Post Type, used to generate correct labels
  plural: Projects

  # [optional] By default, the menu name label is the same as the "plural" value.
  menu_name: My Projects

  # [optional] Default value is true
  # https://codex.wordpress.org/Function_Reference/register_taxonomy#hierarchical
  hierarchical: true

  # [optional] Default value is true
  # https://codex.wordpress.org/Function_Reference/register_taxonomy#show_admin_column
  show_admin_column: true
```

For all other fields and their defaults, please see the available parameters at the official [WordPress Codex]( https://codex.wordpress.org/Function_Reference/register_taxonomy).
