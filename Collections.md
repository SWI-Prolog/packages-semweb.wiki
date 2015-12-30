Observations:
  * Collections are part of RDF not RDFS.

Proposals:
  * Rename arguments:
    * `DB` → `Graph`
    * `Set` → `Collection`
  * Rename predicates:
    * `rdfs_member/2` → `rdf_member/2`
    * `rdfs_list_to_prolog_list/2` → `rdf_list/2`
    * `rdfs_assert_list/[2,3]` → `rdf_assert_list/[2,3]`
  * Support recursive lists for `rdf_list/2` and `rdf_assert_list/[2,3]`.