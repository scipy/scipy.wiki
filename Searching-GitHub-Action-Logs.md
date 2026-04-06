When debugging a CI failure, it is sometimes useful to know if that CI failure has occurred before. For a single run, you can search inside the action using Ctrl-F. However, GitHub does not support search across multiple logs.

We have a search tool which can search across all action logs, and provide various kinds of statistics about jobs. It can be found here: https://actions-search.scicftest.com/actions/scipy/scipy/

The most important page is the "[Search Jobs](https://actions-search.scicftest.com/actions/scipy/scipy/search/)" page.

Here are some examples of things that you can do with this tool.

* Search a specific error message. For example, if you wanted to search logs where the message "\`meson\` executable not found. Exiting.", you can do that with this search. https://actions-search.scicftest.com/actions/scipy/scipy/search/?log_contents__exact=%60meson%60+executable+not+found.+Exiting.
* Show jobs that failed on a particular OS. For example, if you wanted to search for Linux jobs which also failed, you can do that with this search: https://actions-search.scicftest.com/actions/scipy/scipy/search/?os__eq=Linux&status__eq=failure
* Show jobs that ran on a particular architecture.
* Show jobs that ran on main using the "Branch" operator.
* Show jobs belonging to a particular workflow.
* Show jobs that read or wrote to a particular cache key, or a particular prefix of a cache key.
* In general, these search operators can be ANDed together in any arbitrary way.
* It also supports a set of "advanced search operators." Examples include:
   * Number of bytes written to cache, which allow you to find jobs writing unusually small or large caches.
   * Ccache hit rate, which allows you to find ccache usage that is incorrectly configured.

The search tool works by polling GitHub's API for Actions updates. It might not be fully up to date - it could take about half an hour for a finished job to be updated in the search index. You can use the [Troubleshoot actions sync issues](https://as-staging.scicftest.com/actions/scipy/scipy/sync/) page to see what jobs are still waiting for sync, and you can hurry any particular job's sync along by navigating to that job, and pressing "Run Sync Immediately."

Contact @nickodell regarding outages in this service.
