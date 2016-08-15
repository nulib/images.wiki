Start the Rails console:

`bundle exec rails c`

Create the collection:

    pid = "CREATE-AN-IDENTIFIER-OR-MINT-ONE"
    coll = InstitutionalCollection.new( pid: pid )

    # Choose the unit and title, separated by the "|" character
    coll.title = "ORGIZATIONAL-UNIT-NAME|COLLECTION-TITLE"
    coll.rightsMetadata
    coll.default_permissions

    # Set the permissions to whatever you need
    coll.default_permissions= [{:type=>"group", :access=>"read", :name=>"public"}]
    coll.save

Add an image to the collection:

    img = Multiresimage.find("PID") # Use an existing image's pid

    # Remove the relationship the image currently has
    old_coll = InstitutionalCollection.find(img.institutional_collection_id)
    img.remove_relationship( :is_governed_by, old_coll )
    ActiveFedora::Base.find(img.pid).update_index

    # Add the relationship to the new collection
    img.add_relationship( :is_governed_by, coll )
    img.save

    # Have to re-index manually after saving
    ActiveFedora::Base.find(img.pid).update_index