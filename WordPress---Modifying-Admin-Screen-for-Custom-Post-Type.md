```
// Formatting People for WordPress Admin
function d5_columns_head($columns) {
  unset( $columns['title'] );

  $custom_columns = array(
    'family_name' => 'Family Name',
    'given_names' => 'Given Names',
  );

  $custom_columns = array_merge( $custom_columns, $columns );
  return $custom_columns;
}

// SHOW THE FEATURED IMAGE
function d5_columns_content($column_name, $post_ID) {
  if ($column_name == 'family_name') {
      $family_name = get_field( 'family_name', $post_ID);
      if ($family_name) {
          echo "<a class='row-title' href='" . get_edit_post_link( $post_ID ) . "'>" . $family_name ."</a>";
      }
  }

  if ($column_name == 'given_names') {
    $given_name = get_field( 'given_names', $post_ID);
    if ($given_name) {
        echo $given_name;
    }
  }
}

function d5_sortable_columns( $columns ) {
    $columns['given_names'] = 'given_names';
    $columns['family_name'] = 'family_name';
 
    //To make a column 'un-sortable' remove it from the array
    //unset($columns['date']);
 
    return $columns;
}

add_filter('manage_person_posts_columns', 'd5_columns_head');
add_action('manage_person_posts_custom_column', 'd5_columns_content', 10, 2);
add_filter('manage_edit-person_sortable_columns', 'd5_sortable_columns');

function person_relationship_result( $title, $post, $field, $post_id ) {
	
	// load a custom field from this $object and show it in the $result
  $family_name = get_field('family_name', $post->ID);
  $given_names = get_field('given_names', $post->ID);
	
	// append to title
	$title = $family_name . ', ' . $given_names;
	
	// return
	return $title;
	
}
add_filter('acf/fields/post_object/result/name=person', 'person_relationship_result', 10, 4);

function person_post_object_query( $args, $field, $post_id ) {
	
  // Get the search text
  $the_search = $args['s'];
  
  // Remove it so ACF won't search the posts based on title
  unset($args['s']);
  
  // Search based on custom field
  $args['meta_key'] = 'family_name';
  $args['meta_value'] =  $the_search;
  $args['meta_compare'] = 'LIKE';
  
// return
  return $args;
  
}

// filter for a specific field based on it's name
add_filter('acf/fields/post_object/query/name=person', 'person_post_object_query', 10, 3);


add_action('admin_init', 'admin_init_example_type');
 
/**
* hook the posts search if we're on the admin page for our type
*/
function admin_init_example_type() {
    global $typenow;
 
    if ($typenow === 'person') {
        add_filter('posts_search', 'posts_search_person', 10, 2);
    }
}
 
/**
* add query condition for custom meta
* @param string $search the search string so far
* @param WP_Query $query
* @return string
*/
function posts_search_person($search, $query) {
    global $wpdb;
 
    if ($query->is_main_query() && !empty($query->query['s'])) {
        $sql    = "
            or exists (
                select * from {$wpdb->postmeta} where post_id={$wpdb->posts}.ID
                and meta_key in ('family_name','given_names')
                and meta_value like %s
            )
        ";
        $like   = '%' . $wpdb->esc_like($query->query['s']) . '%';
        $search = preg_replace("#\({$wpdb->posts}.post_title LIKE [^)]+\)\K#",
            $wpdb->prepare($sql, $like), $search);
    }
 
    return $search;
}
```