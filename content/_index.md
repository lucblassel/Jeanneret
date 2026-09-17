+++
template="profile.html"

[extra]
# Adds a section title "Latest Posts" that shows 
# the latest posts in reverse chronological order 
# up to the specified limit.
show_latest_posts = 2
# Adds a thin border around profile picture.
profile_border = true
# Adds bio text under the profile picture (can use markdown).
bio = """
# Charles-Edouard Jeanneret
Hi I'm Charles Edouard. When I was alive, I was an architect and designer.
Read more [about me](@/about/_index.md).

Check out my latest posts below, or see the [whole list](@/posts/_index.md)!
"""
+++

## Some Featured Work 
<!-- This shortcode shows the entries in the specified bibtex with the `featured = {true}` field -->
{{ <featured_bibtex_entries bibtex_path="@/about/references.bib"/> }}


