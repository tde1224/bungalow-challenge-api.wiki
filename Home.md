Welcome to the bungalow-challenge-api wiki!

This is a simple API i have created using Django, django_restframework, and django_filters.

In the data folder there is a file called _csv_importer.py_. Before importing any data, be sure to specify the path name in the_ csv_importer_ file. I wrote this script to ingest the data set and it can be run by utilizing the command `python manage.py shell < data/csv_importer`

I created one simple view that can be utilized to fully query the dataset. 

The URL structure is `<hostname>/api/data/<queries>`

One may also POST data to this URL in order to create a new record. 

Valid queries are documented below and all of them can be chained together.

    id: ids must match exactly
    EX: <hostname>/api/data/?id=400

    area_unit: area unit will search the data set for case insensitive, partial string matches for the area_unit object property
    EX: <hostname>/api/data?area_unit=sQ

    min_bathrooms: will exclude any value less than the specified parameter for the bathrooms object property
    EX: <hostname>/api/data?min_bathrooms=2

    max_bathrooms: will exclude any value greater than the specified parameter for the bathrooms object property
    EX:<hostname>/api/data?max_bathrooms=2

    Chaining Example: <hostname>/api/data?min_bathrooms=2&max_bathrooms=5 will return all records with at least two bathrooms and no more than five bathrooms

    min_home_size: will exclude any value less than the specified parameter for the home_size object property

    max_home_size: will exclude any value greater than the specified parameter for the home_size object property

    home_type: will search the data set for case insensitive, partial string matches in this object property

    min_last_sold_date: will exclude any value less than the specified parameter for the last_sold_date object property

    max_last_sold_date: will exclude any value greater than the specified parameter for the last_sold_date object property

    min_last_sold_price: will exclude any value less than the specified parameter for the last_sold_price  object property

    max_last_sold_price: will exclude any value greater than the specified parameter for the last_sold_price  object property

    link: will search the data set for case insensitive, partial string matches in this object property

    min_price: will exclude any value less than the specified parameter for the price object property

    max_price: will exclude any value greater than the specified parameter for the price object property

    min_property_size: will exclude any value less than the specified parameter for the property_size object property

    max_property_size: will exclude any value greater than the specified parameter for the property_size object property

    min_rent_price:will exclude any value less than the specified parameter for the rent_price object property

    max_rent_price: will exclude any value greater than the specified parameter for the rent_price object property

    min_rentzestimate_amount: will exclude any value less than the specified parameter for the rentzestimate_amount object property

    max_rentzestimate_amount: will exclude any value greater than the specified parameter for the rentzestimate_amount object property

    min_rentzestimate_last_updated: will exclude any value less than the specified "YYYY-MM-DD" parameter for the rentzestimate_last_updated object property

    max_rentzestimate_last_updated:  will exclude any value greater than the specified "YYYY-MM-DD" parameter for the rentzestimate_last_updated object property

    min_tax_value: will exclude any value less than the specified parameter for the tax_value object property

    max_tax_value: will exclude any value greater than the specified parameter for the tax_value object property

    min_tax_year: will exclude any value less than the specified parameter for the tax_year object property

    max_tax_year: will exclude any value greater than the specified parameter for the tax_value object property

    min_year_built: will exclude any value less than the specified parameter for the year_built object property

    max_year_built: will exclude any value greater than the specified parameter for the year_built object property

    min_zestimate_amount: will exclude any value less than the specified parameter for the zestimate_amount object property

    max_zestimate_amount: will exclude any value greater than the specified parameter for the zestimate_amount object property

    zillow_id: will search the data set for case insensitive, partial string matches for the zillow_id object property

    address: will search the data set for case insensitive, partial string matches for the address object property

    city: will search the data set for case insensitive, partial string matches for the city object property

    state: will search the data set for case insensitive, partial string matches for the state object property

    zipcode: will search the data set for case insensitive, partial string matches for the zipcode object property


