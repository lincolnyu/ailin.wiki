

    {
      "version" ："1.0",
      "mediaList" : [
        {
          "id": "some_unique_id",
          "title": "the_title_of_the_item",
          "type": "type", // "movie", "television" ...
          "date": "YYYY[MM[DD]]",
          "role": "the_role_played",
          "director": "the_names_of_the_directors",
          "producer": "the_names_of_the_producers",
          "playwright": "the_names_of_the_playwrights",
          "adaptedFrom": "fropm_which_its_adapted",
          "remarks": "descriptions_about_this_play",
          "link": "link_to_profile_or_descriptive_page",
          "songs": [   // optional, music playlist
             "bgm": "link_to_background_music",  // if there are multiple this points to the background music
             ...
          ]
          "sources": [
            { // either target or playlist should exist or both
              "name" : "name_of_the_source",
              "target" : "link_to_the_main_page",  // optional
              "playlist": [                        // optional
                 "title_of_track1" : "url_of_track1",
                 ...
              ]
            },
            ...
          ],
          "sourceRemarks", "unavailable" // Optional. Default is null/empty.
                                         // "unavailable" will be translated to a pre-defined message with author's email.
                                         // Quick comments in which '告知作者' will be attached with author's email link
                                         // Comments containing XAML are supported to be parsed to generate UI
        },
        ...
     ]
    }