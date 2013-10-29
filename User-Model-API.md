### User methods

* @user.<b>comments</b> (all states)
* @user.<b>my_comments</b> (draft, published)
* @user.<b>my_comments_count</b>

Cache counters methods

* @user.<b>recalculate_my_comments_counter!</b>
* @user.<b>recalculate_comcoms_counters!</b>

Comments methods

* @user.<b>comments</b>
* @user.<b>comments_sum</b>
* @user.<b>draft_comments_count</b>
* @user.<b>published_comments_count</b>
* @user.<b>deleted_comments_count</b>

Comcoms methods

* @user.<b>comcoms</b>
* @user.<b>comcoms_sum</b>
* @user.<b>draft_comcoms_count</b>
* @user.<b>published_comcoms_count</b>
* @user.<b>deleted_comcoms_count</b>

### Commentable methods

* @post.<b>comments</b>
* @post.<b>draft_comments_count</b>
* @post.<b>published_comments_count</b>
* @post.<b>deleted_comments_count</b>
* @post.<b>comments_sum</b> (draft + published)
* @post.<b>recalculate_comments_counters!</b>

Denornalization methods

* @post.<b>commentable_title</b>
* @post.<b>commentable_url</b>
* @post.<b>commentable_state</b>