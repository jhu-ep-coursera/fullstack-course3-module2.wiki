# Frequently Asked Questions (FAQs) - Course 3 Module 2
If you have have a general question that is not specific to the Module 2 content, it may have already been answered [here](https://github.com/jhu-ep-coursera/fullstack-course1-module1/wiki/Home/).

Course 3 Module 1 FAQs are [here](https://github.com/jhu-ep-coursera/fullstack-course3-module1/wiki)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
## Table of Contents

## [Advanced Find](#advanced-find-1)

- [Q: How do I correctly use `find` with the aggregation framework?](#q-how-to-correctly-use-find-with-aggregation-framework)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Advanced Find

### Q: How to correctly use find with aggregation framework

The following query is not working for me:

    Photo.find_photos_for_place(@id).aggregate([
                                         {:$skip=> offset},
                                         {:$limit=> limit}
                                     ]).each {|doc| photos &lt;&lt; Photo.new(doc)}

**A:** This query is mixing regular find with aggregation framework. That will not work. The `find()` is not executed and only what you placed in the aggregate pipeline will execute. Use

    .skip(#)
    .limit(#)

on the result from Photo.find_photos_for_place. Example

    def photos(offset=0, limit=nil)
      view=Photo.find_photos_for_place
      view.skip(offset)
      view.limit(limit)  if limit
      view.map {|r| ... }

Let's go through step by step:

    > Photo.find_photos_for_place(place.id).class
    => Mongo::Collection::View

A View. The query has not executed yet.

    > Photo.find_photos_for_place(place.id).first
    places_development.find | STARTED | {"find"=>"fs.files", "filter"=>{:"metadata.place"=>BSON::ObjectId('56d8f925e301d0390200000c')}}

    => {"_id"=>BSON::ObjectId('56d...

A result. The query has executed.

    > Photo.find_photos_for_place(place.id).aggregate([])
    (no query)
    > Photo.find_photos_for_place(place.id).aggregate([]).class
    => Mongo::Collection::View::Aggregation

Attempting to append aggregate commands to find does not execute the find. It returns a View::Aggregation

    > Photo.find_photos_for_place(place.id).aggregate([]).to_a
    places_development.aggregate | STARTED | 
               {"aggregate"=>"fs.files", "pipeline"=>[], "cursor"=>{}}
    => 6

    > Photo.find_photos_for_place(place.id).to_a.count
    places_development.find | STARTED | {"find"=>"fs.files", "filter"=>    {:"metadata.place"=>BSON::ObjectId('56d8f925e301d0390200000c')}}
    => 1

Executing the View::Aggregation only executes the aggregation pipeline. It does not execute find. Since our pipeline asks for all documents, we get size (6) instead of one (1).