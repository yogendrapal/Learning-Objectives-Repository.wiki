Drupal Installed
Created a hierarchy for domain >1:N> subject >1:N> topic >1:N> learning objective.
All are content types and I used entity reference to maintain the relationship.

### Simplification of creation of learning objective
Bring the node edit form in a block using * Entity Form Block module * to use in multiple places, currently showing at front page only.

Hide all other form edit fields in default content edit form. Later, create an another form edit display mode.

Create a Taxonomy called Bloom and add Bloom's taxonomy terms and verbs in an hierarchical order.

Add this taxonomy term to learning objectives using entity reference field.

* special_taxonomy_tagging_in_body Module create a problem and should not be installed. *

### Search Functionality
installed Search API module

### Views related modules
Views Bootstrap

### User Dashboard
Charts module will be useful to represent visual information. (not installing now)
