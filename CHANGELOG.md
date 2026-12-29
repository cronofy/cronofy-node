# [v3.9.0]

* Reject a `next_page` outside the configured API origin, so the access token is only sent to Cronofy
* Send the client secret only in the `Authorization` header for Bookable Events [#120]

# [v3.8.5]

* Document `revokeAuthorization` options and behaviour [#116] - thanks @bensynapse!

# [v3.8.4]

* Bump axios dependency to version 1.12.0 #[107]

# [v3.8.3]

* Bump axios dependency to version 1.11.0 #[106]

# [v3.8.2]

* Bump axios dependency to version 1.6.8 #[98]

# [v3.8.1]

* Bump axios dependency to version 1.6.0 #[97]

# [v3.8.0]

* Add bookable events support [#95] - thanks @tia-hrodriguez

# [v3.7.1]

* Update package description

# [v3.7.0]

* Use Axios to replace Request that is deprecated [#90]- thanks @gl-aagostino!

# [v3.6.0]

* Adds support for Update External events [#87]- thanks again @tia-svazquez!

# [v3.5.2]

* Adds support for Available Period endpoints [#85], [#86] - thanks @tia-svazquez!

# [v3.5.1]

* Normalize the value of `data_center`, including fallback when passed the value `us` [#83]

# [v3.5.0]

* Add `hmacValid` to verify the HMAC of push notifications [#77]
* Fix `readAvailabilityRule` being a POST when it should be a GET [#78][#79]
* Update dev dependencies and CI


[v3.8.5]: https://github.com/cronofy/cronofy-node/releases/tag/v3.8.5
[v3.8.2]: https://github.com/cronofy/cronofy-node/releases/tag/v3.8.3
[v3.8.2]: https://github.com/cronofy/cronofy-node/releases/tag/v3.8.2
[v3.8.1]: https://github.com/cronofy/cronofy-node/releases/tag/v3.8.1
[v3.8.0]: https://github.com/cronofy/cronofy-node/releases/tag/v3.8.0
[v3.7.1]: https://github.com/cronofy/cronofy-node/releases/tag/v3.7.1
[v3.7.0]: https://github.com/cronofy/cronofy-node/releases/tag/v3.7.0
[v3.6.0]: https://github.com/cronofy/cronofy-node/releases/tag/v3.6.0
[v3.5.2]: https://github.com/cronofy/cronofy-node/releases/tag/v3.5.2
[v3.5.1]: https://github.com/cronofy/cronofy-node/releases/tag/v3.5.1
[v3.5.0]: https://github.com/cronofy/cronofy-node/releases/tag/v3.5.0

[#116]: https://github.com/cronofy/cronofy-node/pull/116
[#106]: https://github.com/cronofy/cronofy-node/pull/106
[#98]: https://github.com/cronofy/cronofy-node/pull/98
[#97]: https://github.com/cronofy/cronofy-node/pull/97
[#95]: https://github.com/cronofy/cronofy-node/pull/95
[#90]: https://github.com/cronofy/cronofy-node/pull/90
[#87]: https://github.com/cronofy/cronofy-node/pull/87
[#86]: https://github.com/cronofy/cronofy-node/pull/86
[#85]: https://github.com/cronofy/cronofy-node/pull/85
[#83]: https://github.com/cronofy/cronofy-node/pull/83
[#79]: https://github.com/cronofy/cronofy-node/pull/79
[#78]: https://github.com/cronofy/cronofy-node/issues/78
[#77]: https://github.com/cronofy/cronofy-node/pull/77
