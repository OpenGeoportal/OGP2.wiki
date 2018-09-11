# OGP Roadmap and Planning

## Proposals (in progress)
1. Moving to the GeoBlacklight schema. For us, I think that largely means the ability to ingest GeoBlacklight documents/records, able to handle the described resources correctly (so, adding support for IIIF maps, etc.), and able to write GeoBlacklight documents out to OpenGeoMetadata. OGP hasn’t participated that much in OpenGeoMetadata, but we should. I think it's very worthwhile. I don’t think it necessarily means copying their Solr schema and queries verbatim. I would like to have an optional ‘heat map’ layer using Solr heat map facets, for example, which requires using a different Solr spatial type. We also currently use synonyms to improve search results. Yes, we are overdue for an update. 

2. Moving to GeoBlacklight schema also includes handling for serving metadata. We should talk about whether it is better to pull directly from the OGM GitHub repository or serve the metadata locally. There are pros and cons to both solutions.  

3. Moving the master branch to Leaflet and away from Google services. The days of free use of Google map APIs is already over for new users and not guaranteed for those of us who are grandfathered in. Some of this is folding in work that has been done, but some work remains to style controls and replicate existing functionality. 

4. The more troublesome part is the replacement for the Google geocoder. Results with bounding boxes are highly preferred. Nominatum? 

5. Build a modular security model to support Shibboleth and others. Mostly just need to structure the code properly to leverage Spring Security. Some work toward storing application state in the session has been done, so that if the user is redirected to another page during auth they don’t lose state.

6. Look into reviving ‘MapIt’ with Carto and/or ArcGIS Online integration. 

7. Update the javascript build process. It's currently pretty painful to do javascript development in OGP. Using a more modern javascript build tool could help a lot. I’ve done a few projects with bower/grunt, browserify, and a few with webpack. I lean towards webpack, but could be convinced to go with something else.