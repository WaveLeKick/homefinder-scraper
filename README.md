[Homefinder Scraper](https://apify.com/getdataforme/homefinder-scraper?fpr=data)

# homefinder_scraper

Search and Extract Unlimited HomeFinder Property Listings. **homefinder_scraper** allows you to extract real estate property details, including price, description, amenities, and other important listing information directly from HomeFinder listings.

`Note: Please activate Proxy to get the result without blockage.`

Running without a proxy may lead to blocked data extraction.

## How the homefinder_scraper works

- Rent the **homefinder_scraper** and you will get a **2-hour free trial** to test the actor and check if it meets your needs.
- Enter the specific property listing URL in the **"startUrls"** input field. This will allow you to extract data from the property listing of interest.
- The scraper extracts detailed property information, such as price, square footage, bedrooms, bathrooms, and more.

### Input Format

```
{
    "proxyConfiguration": {
        "useApifyProxy": true
    },
    "startUrls": [
        {
            "url": "https://homefinder.com/property/685993702/4911-Pyrolite-Flats-San-Antonio-TX-78253",
            "method": "GET"
        }
    ]
}
```

### homefinder_scraper Output Result Sample

Once the scraper runs successfully, you will get the following result with the extracted property details:

```
[
    {
        "crawl_date": "2025-02-21 11:13:21",
        "source_name": "homefinder",
        "product_url": "https://homefinder.com/property/685993702/4911-Pyrolite-Flats-San-Antonio-TX-78253",
        "title": "4911 Pyrolite Flats, San Antonio, TX 78253 | HomeFinder | 685993702",
        "@type": "House",
        "floorSize": "1650",
        "numberOfRooms": "undefined",
        "Price": "$348,500",
        "bedrooms": "3 Beds",
        "bathrooms": "2 Baths",
        "squareFeet": "1,650 sqft",
        "estimatedMortgage": "$1,833/mo",
        "description": "The Brown is a single-story, 1651 square foot, 3 bedroom, 2 bathroom, 2-car garage layout. Designed with you and your family in mind, this layout features a separate dining space that leads to an open kitchen. The kitchen includes plenty of cabinet storage, granite countertops, subway tile backsplash, stainless steel appliances, gas cooking range, and deep kitchen island facing the living room. The large first bedroom suite is located off the family room and features double vanity sink, separate tub and walk-in shower, private water closet, and a spacious walk-in closet. Spacious secondary bedrooms with...",
        "addressLocality": "San Antonio",
        "addressRegion": "TX",
        "postalCode": "78253",
        "streetAddress": "4911 Pyrolite Flats",
        "latitude": null,
        "longitude": null,
        "imageUrl": "https://d26tqmt1mjuqkn.cloudfront.net/_img_/685993702/9022e57a06e3dce9ff20f82cb27ccb1d3d777210/800"
    }
]
```

### Output Fields Explanation:

- `crawl_date`: Date and time when the property was crawled.
- `source_name`: The source of the property data (in this case, "homefinder").
- `product_url`: The URL to the property listing.
- `title`: The title of the property listing (typically the address or property ID).
- `@type`: The type of dwelling (e.g., "House").
- `floorSize`: Total area of the property in square feet.
- `numberOfRooms`: The number of rooms (if available).
- `Price`: Listed price of the property.
- `bedrooms`: Number of bedrooms in the property.
- `bathrooms`: Number of bathrooms in the property.
- `squareFeet`: Total square footage of the property.
- `estimatedMortgage`: Estimated monthly mortgage payment for the property.
- `description`: Description of the property and its features.
- `addressLocality`: The city where the property is located.
- `addressRegion`: The state where the property is located.
- `postalCode`: The zip code of the property.
- `streetAddress`: The street address of the property.
- `latitude` and `longitude`: The geographic coordinates of the property (if available).
- `imageUrl`: URL to the property’s main image.

### Support

For more custom outputs or bug reports, please contact us at **[support@getdataforme.com](mailto:support@getdataforme.com)** or report an issue. You can easily reach out to us here: [Contact Us](https://getdataforme.com/contact/)

Please remember to include an email subject and specific details about your custom support request.

Thank you!