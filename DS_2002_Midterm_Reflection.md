# DS 2002 Midterm Reflection

## Reflection Question 1: Data Quality Impact

One specific data quality issue occurred with the supplier assignments in the Product catalog. The suppliers were mismatched to their associated products, causing inconsistencies in the data that would have assigned a product to the wrong supplier. For example, Roku was matched with one of the Pop Tarts products, when it should have been matched with the streaming stick. Another example was Frito-Lay being matched with an LED flashlight, when it should have been assigned to chips variety pack. This required me to initially use logic rather than data cleaning and do some quick external checks to correctly match each product with its corresponding supplier. Then, once I had a good sense for accurate product and supplier pairings, I created a Product to Supplier dictionary map within Colab to facilitate correct assignments. For example, ‘Pop-Tarts Strawberry’ : “Kellogg’s”, correctly matched the Pop-Tarts to the Kellogg brand. What would have happened had I not corrected this is that the distribution centers would have been relying on suppliers that don’t sell the product they were initially assigned to, creating the potential for mix-ups in what products to supply to meet the hurricane demand.

## Reflection Question 2: ETL Trade-Offs

Missing timezones, and coordinates were handled using a function that directly added the relevant data directly to the csv. Conditions were made for if a city was outside of the Eastern time zone so that it would be registered as central instead. For the distribution centers, a dictionary was added in the function that generated weather data for them rather than another separate function to clean the centers.

An alternative approach would be to have a new function to clean the distribution centers, this could be a more future proof option but due to my current skills level and quality of the data it is difficult to account for all situations outside of this one. Another approach could have been to simply drop the store data that did not have the applicable data for data collection, but this would have rendered all the weather data for that store and it’s transactions unusable because it would be impossible to see the weather statistics for that store and the purchase trends over time as the weather worsened.

## Reflection Question 3: Pipeline Trust

We agree that the pipeline was the biggest risk. Misclassifying the products through discrepancies between SKU, product name, and supplier would have caused inconsistent information to be sent to distribution centers. That would have caused confusion over whether the supplier, the SKU, or the product name was the accurate information to follow. This would have led to challenges to meet consumer demands during a natural disaster event.

Where I believe our data pipeline is most fragile is that it only gives product information for 23 product types (after consolidation), even though Walmart sells thousands of different products. This means that there are potentially products that Walmart sells that are in high demand during a hurricane that the product catalog doesn’t address.

Additionally, the weather generation is fragile as it is tailored to this specific model and dataset. I do not know of any way to generate location and timezone data based on city name alone, which makes this fragile if any other stores are added without proper documentation of their geographical location and timezones. The weather joining is also fragile because it depends on store ids and timestamps being present that can be overlapped, so if any timestamp data is missing then those rows will be dropped by the pipeline, losing that data.

## Reflection Question 4: Business vs. Data

For question 5, we definitely had incomplete data. Our board games, playing cards, and the entertainment category as a whole saw sales rise by 160%, 99%, and 145%, respectively. The transaction data and the database, however, showed gaps between their respective datasets. These gaps made the risk of over-ordering products based on faulty data very real. However, there was an alternative risk of ordering too little. These two issues present very different risks: one for Walmart's business health, and the other very real risks to customers in the middle of a hurricane. Our recommendation was based on the need to check each store’s current stock and ordered shipments, and to send extra products, such as board games, where necessary.

With more time, I believe it would be prudent to compare sales data more carefully. With better data, I would check whether these increases in sales happened during other events and whether both sources of sales data agree. If these increases held up, I would be more confident in recommending extra stock to stores.

## Reflection Question 5: Team Collaboration

### Mark

We divided the work so that each person had a hand in someone else’s task in a way except for data cleaning. We separated all the tasks by the skills necessary to complete them, so that sqlite, weather api and joining, and weather cleaning were three separated tasks that our group of three could divide evenly. If we had another week I would have looked into more future proofing methods and maybe a method of finding locating geographical store locations automatically instead of having to add them manually for the specific store.

**JS:** contributed excellent leadership skills and involvement to maintain team contact. He also contributed his experience in computer and data science as a whole to be a reference for us as well as use it to our advantage by taking initiative and coding.

**Michael:** Contributed his perseverance, dedication, and attention to detail in cleaning the data rigorously. He reordered all the product suppliers in a way that makes sense without dropping any rows, canonized the skus so that they are readable and applicable to the transaction data. He worked with lots of data and kept track of all of it so that nothing was missing after it got cleaned.

### JS

I believe we worked somewhat effectively as a team, there was consistent weekly meetings we had throughout the midterm project, sometimes multiple times a week when necessary. We would communicate quite frequently to help eachother out whenever there were certain issues or roadblocks someone faced, such as when Michael had an issue with how we was supposed to ingest and process the SQLite dataset. Mark and I provided our thoughts and knowledge on how to process it and we worked out best steps to move forward. There was still an importance on having responsibility for your specific work as I believe it allowed everyone to confirm, practice, and grow their skills throughout this midterm project.

**Mark:** Provided great questions that helped us think about how we should approach this project. Also contributed his knowledge of programming to ensure that people were able to approach any problems in the correct way. All of his joins and API calls worked perfectly on first try and helped us work on other necessary parts of the project sooner than expected.

**Michael:** Worked extremely hard on his data cleaning aspect. This was the aspect we were worried most about and encountered issues with as it involved steps that we would be approaching for the first time and we would not notice issues with this until it was too late in the project. Michael took responsibility for what was arguably the most important section and thoroughly went through every single aspect of data cleaning to ensure that we had good work to build our joins, analysis, and charts off of.

### Michael

I think we did a good job of initially establishing roles and delegating responsibility evenly. Since JS is more knowledgeable and experienced in data analytics and visualization, he was a helpful resource throughout. I was transparent that this was my first real data science course, and both Mark and JS were willing to confirm my work and responded promptly on problem-solving techniques when I ran into problems. Mark displayed great perseverance, and was successfully able to execute joins even when they initially didn’t work. He provided a good example of how to wrangle with problems and diagnose the root cause. JS did a great job of essentially leading the progression of the project and ensuring we were on time. He also did a very effective job of helping us curate a presentation that effectively showcases our process and results. The visualizations that were created were effective at telling the story of our findings, and I was able to learn from both Mark and JS as someone who hasn’t yet taken a data visualization course myself. I think we all did a good job of responding promptly to ensure we stayed on task, and we were able to get everything done on a time, which I think is a testament to our time management. Overall, I think I extracted a lot of value from this project and can now apply my data cleaning skills to more projects and professional experiences.
