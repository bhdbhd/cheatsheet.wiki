## Drupal generator

`drush eval "
for (\$i = 0; \$i < 50; \$i++) {
  \$node = \Drupal\node\Entity\Node::create([
    'type' => 'page',
    'title' => 'Test Page ' . (\$i + 1),
    'body' => ['value' => '<p>This is test page ' . (\$i + 1) . ' for pagination testing.</p>', 'format' => 'basic_html'],
    'status' => 1,
    'uid' => 1,
  ]);
  \$node->save();
  echo 'Created: Test Page ' . (\$i + 1) . \"\n\";
}
"`

`ddev drush eval "
for (\$i = 0; \$i < 50; \$i++) {
  \$node = \Drupal\node\Entity\Node::create([
    'type' => 'event',
    'title' => 'Test Page ' . (\$i + 1),
    'status' => 1,
    'uid' => 1,
    'moderation_state' => 'published',
  ]);
  \$node->save();
  echo 'Created: Test Page ' . (\$i + 1) . \"\n\";
}
"`

## terminus commands
`terminus drush <site>.<env> -- php:eval "echo file_get_contents('sites/default/settings.php');"`
