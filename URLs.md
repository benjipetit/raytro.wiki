### General

* `/`: homepage

### Retrospective

* `/retrospective/<int:retrospective_id>/`: retrospective page
* `/retrospective/create/`: create retrospective
* `/retrospective/<int:retrospective_id>/delete/`: delete retrospective

### Comments

*`/retrospective/<int:retrospective>/comment`: post a new comment
*`/retrospective/<int:retrospective>/comment/<int:comment_id>/delete`: delete a comment