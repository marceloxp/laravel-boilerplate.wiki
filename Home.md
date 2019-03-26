# Laravel Boilerplate - Hints

## Hooks

### Admin

#### Index

**Field**

```php
public function hooks_index($table_name)
{
	Hook::add_filter
	(
		sprintf('admin_index_%s_name', $table_name),
		function($display_value, $register)
		{
			return sprintf('<i>%s</i>', $display_value);
		},
		10, 2
	);
}
```

**Image**

```php
public function hooks_index($table_name)
{
	Hook::add_filter
	(
		sprintf('admin_index_%s_image', $table_name),
		function($display_value, $register)
		{
			return $this->getUploadedFile($display_value, 100);
		},
		10, 2
	);
}
```

#### Show

**Field**

```php
public function hooks_show($table_name)
{
	Hook::add_filter
	(
		sprintf('admin_show_%s_name', $table_name),
		function($display_value, $register)
		{
			return sprintf('<i>%s</i>', $display_value);
		},
		10, 2
	);
}
```

**Image**

```php
public function hooks_show($table_name)
{
	Hook::add_filter
	(
		sprintf('admin_show_%s_image', $table_name),
		function($display_value, $register)
		{
			return $this->getUploadedFile($display_value, 100);
		},
		10, 2
	);
}
```