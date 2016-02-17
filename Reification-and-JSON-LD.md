Sometimes we need to add context around a relationship. An extra level in indirection often helps.

Take for example the statement:

    <blade_runner> <stars> <harrison_ford> .

This is an unambiguous statement, however, the same can't be said for the statement:

    <hamlet> <stars> <laurence_olivier> .

After all there may only be only one Laurence Olivier but there have been many productions of Hamlet, both stage and film. One solution to this would be to add more facts about the relationship <acts_in> and that would be a reasonable approach. Perhaps we could be really meta and start describing the whole statement as an entity in itself. Something like:

    <larry_in_hamlet> <subject> <hamlet> .
    <larry_in_hamlet> <predicate> <stars> .
    <larry_in_hamlet> <object> <laurence_olivier> .
    <larry_in_hamlet> <occurs> "1948" .
    <larry_in_hamlet> <media> "movie" .

However that doesn't sit particularly well with the object focused nature of JSON (and therefore JSON-LD.) Another solution would be to adjust our model slightly and introduce the notion of Production, so we might now say:

    <hamlet> <has_production> <hamlet_movie_1948> .
    <hamlet_movie_1948> <stars> <laurence_olivier> .

This approach is a much better fit for JSON. And it is arguably a better, more accurate, model. Certainly introducing the notion of Production explicitly mirrors how we might commonly talk about the matter at hand. The programmer working with the JSON now just has to deal with:

    {
      "@id": "uri:hamlet",
      "production": {
        "@id": "uri:hamlet_movie_1948",
        "stars": {
          "@id": "uri:laurence_olivier"
        }
      }
    }




