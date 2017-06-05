You can perfom simple join request.

Assuming you have a model of 2 classes/cores User and Company:
  `  `
      `public class User`
      `{`
            `[LinqToSolrKey("id")]`
            `public int id { get; set; }`
            `public string name { get; set; }`
      `}`


      `public class Company`
      `{`
            `[LinqToSolrKey("id")]`
            `public int id { get; set; }`
            `public string name { get; set; }`

            `public int? UserId { get; set; }`

            `[LinqToSolrForeignKey("UserId")]`
            `public User User { get; set; }`
      `}`

Pay attention to 2 custom attributes. If you want to use joins you have to define Key fields and foreign key fields explicitly.
 - LinqToSolrKey - an attribute to define key field (unique id) of specific core.
 - LinqToSolrForeignKey - an attribute to define foreign key field of specific core.

Now, you are ready to perform a request with join.

` var doc = _solrService.AsQueryable<Company>().Where(x => x.User.name.StartsWith("User2")).ToList();`
Will return all documents from core Company, where joined user name contains User2.