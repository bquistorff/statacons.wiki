When working with a remote cache, you may want to disable the cache while you have work in progress so that you do not push incomplete work to the cache nor pick up new data from the cache while you are working.

The standard way to do this is to add `--cache-disable` (or `--cache-readonly`) on the command line, then `--cache-force` when your work is complete. However, this is inconvenient and hard to remember consistently.

Here are two ways you can reverse the default. That is, by default the cache will be disabled, and then when your work is complete you can activate the cache.

# Method 1: set `SCONSFLAGS` environment variable

Add `--cache-disable` to the `SCONSFLAGS` environment variable. This will be passed to scons before anything on the command line, so you can then over-ride it from the command line with `--cache-enable`, etc.

This may require that you use only true scons switches when you call `statacons`, not the Stata-like syntax we have provided.

# Method 2: add an `AddOption` in the Sconstruct

As an alternative, some edits to the SConstruct will reverse the default. You can then activate the cache from the command line with `--mycache-enable`. You can include additional options depending on what you want to do, e.g., `--cache-readonly`, `--cache-force` or `--cache-debug=-`. 

Add the following in your SConstruct
```
AddOption('--mycache-enable',
    dest='mycache_enable',
    action='store_true',
    default=False,
    help='mycache enable'
)
CacheDir('cache_directory' if GetOption('mycache_enable') else None)
```
where `'cache_directory'` is the path to your cache, enclosed in single quotes.

Alternatively, if you have defined `cache_dir` in `config_user.ini`, the last line will be
```
CacheDir(env['CONFIG']['Project']['cache_dir'] if GetOption('mycache_enable') else None)
```

Now you can call `statacons` (or `scons`) as follows

Do not use cache:

`statacons` 

Pull from cache but not push:

`statacons --mycache-enable --cache-readonly`

Force a push to the cache:

`statacons --mycache-enable --cache-force`

(The default is only to push objects to the cache when they are built, so if you have already built an object in a previous run you need to specify `--cache-force`)

The other cache options (`--cache-show`, `--cache-debug`) will function normally.