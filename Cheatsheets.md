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
## news_articles
`ddev drush eval 'for ($i = 0; $i < 50; $i++) { $paragraph = \Drupal\paragraphs\Entity\Paragraph::create(["type" => "text", "field_text" => ["value" => "Vivamus molestie consequat tellus, at egestas nibh maximus id. Suspendisse eu risus ac augue ornare vulputate vel et enim. Nullam lacus massa, consequat eget venenatis vitae, pulvinar at ex. Morbi non fermentum massa. Etiam a quam non ex malesuada sollicitudin. Aliquam erat volutpat. Mauris tempor tincidunt sem. Integer rutrum urna nec dolor viverra euismod. Pellentesque porta sem suscipit lorem suscipit, sit amet eleifend nulla malesuada. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Aliquam erat volutpat. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. Duis sed facilisis lacus. Sed consectetur dolor risus, ultrices pharetra magna tristique non. Vivamus eu eleifend dolor.", "format" => "basic_html"], ]); $paragraph->save(); $node = \Drupal\node\Entity\Node::create(["type" => "news_article", "title" => "Test News Article " . ($i + 1), "field_paragraph" => ["target_id" => $paragraph->id(), "target_revision_id" => $paragraph->getRevisionId()], "status" => 1, "uid" => 1, "moderation_state" => "published"]); $node->save(); echo "Created: Test News Article " . ($i + 1) . "\n"; }'`



## events generator

`ddev drush eval "`
`use Drupal\Core\Datetime\DrupalDateTime;`

`for ($i = 0; $i < 50; $i++) {`
  `// Generate a random future date between 1 and 365 days from now`
  `$days_ahead = rand(1, 365);`
  `$future_date = new DrupalDateTime("+" . $days_ahead . " days");`

  `$node = \Drupal\node\Entity\Node::create([`
    `"type" => "event",`
    `"title" => "Test Event " . ($i + 1),`
    `"status" => 1,`
    `"uid" => 1,`
    `"moderation_state" => "published",`
    `"field_event_date2" => $future_date->format("Y-m-d\TH:i:s"),`
  `]);`

  `$node->save();`
  `echo "Created: Test Event " . ($i + 1) . " with date: " . $future_date->format("Y-m-d H:i:s") . "\n";`
`}"`


## terminus commands
`terminus drush <site>.<env> -- php:eval "echo file_get_contents('sites/default/settings.php');"`
## plugin for site clonning
` terminus self:plugin:install pantheon-systems/terminus-site-clone-plugin`
## clone site
`terminus site:clone cambridge-training1-cwp.dev cambridge-training03-cwp.dev`
