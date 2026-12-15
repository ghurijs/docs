---
title: Ghuri for Django developers
description: A side-by-side cheat sheet mapping Django and Django REST framework code to Ghuri.
---

If you know Django, you already know most of Ghuri. This page maps what you write in Python to
what you write in TypeScript. Keep it open while you work through the
[tutorial](/docs/tutorial/part-1-models/).

## The rules of translation

Almost every difference comes from five mechanical rules:

1. **`snake_case` options and methods become `camelCase`.** `max_length` → `maxLength`,
   `order_by` → `orderBy`, `perform_create` → `performCreate`. Settings keys stay `UPPER_SNAKE`,
   and database columns stay `snake_case`.
2. **Keyword arguments become an object.** `filter(title__icontains='x')` →
   `filter({ title__icontains: 'x' })`. The `__` lookup syntax is unchanged.
3. **Anything that touches the database is `async`.** You `await` QuerySets, `get()`, `save()`,
   related objects (`await post.author`) and serializer output.
4. **Nothing is discovered by name.** Apps import their models, migrations and admin modules;
   `INSTALLED_APPS` holds classes; `ROOT_URLCONF` holds the pattern array.
5. **Settings are a function of `env`.** On Workers, configuration and resources arrive with
   each request, so `settings.ts` exports `defineSettings((env) => ({...}))`.

## Project and commands

| Django | Ghuri |
|---|---|
| `django-admin startproject mysite` | `npm create ghuri@latest mysite` |
| `python manage.py startapp blog` | `npx ghuri startapp blog` |
| `python manage.py runserver` | `npm run dev` (`ghuri runserver`) |
| `python manage.py makemigrations` | `npx ghuri makemigrations` |
| `python manage.py migrate` | `npx ghuri migrate` (`--remote` for production D1) |
| `python manage.py createsuperuser` | `npx ghuri createsuperuser` |
| `python manage.py shell` | `npx ghuri shell` (top-level `await` works) |
| `python manage.py dumpdata > data.json` | `npx ghuri dumpdata > data.json` |
| `python manage.py loaddata data.json --database pg` | `npx ghuri loaddata data.json --database pg` |
| (dump + load between two aliases) | `npx ghuri copydata --from default --to pg` |
| `python manage.py test` | `npx ghuri test` (Vitest) |
| `python manage.py show_urls` (django-extensions) | `npx ghuri routes` |
| `python manage.py check --deploy` | `npx ghuri check --deploy` |
| `DJANGO_SETTINGS_MODULE` | `"ghuri": { "settings": "src/settings.ts" }` in `package.json` |
| `settings.py`, `urls.py`, `wsgi.py` | `settings.ts`, `urls.ts`, `index.ts` (Workers) / `server.ts` (Node) |
| `apps.py`, `models.py`, `admin.py` | `app.ts`, `models.ts`, `admin.ts` |
| `call_command('migrate')` | `await callCommand('migrate')` |

## Settings

```python title="settings.py"
SECRET_KEY = os.environ['SECRET_KEY']
DEBUG = os.environ.get('DEBUG') == '1'
INSTALLED_APPS = [
    'django.contrib.contenttypes', 'django.contrib.auth', 'django.contrib.sessions',
    'rest_framework.authtoken', 'django.contrib.admin', 'blog',
]
ROOT_URLCONF = 'mysite.urls'
DATABASES = {'default': dj_database_url.config()}
```

```ts title="src/settings.ts"
export default defineSettings((env) => ({
  SECRET_KEY: env.SECRET_KEY,
  DEBUG: env.DEBUG === 'true',
  INSTALLED_APPS: [ContentTypesConfig, AuthConfig, SessionsConfig, AuthTokenConfig, AdminConfig, BlogConfig],
  ROOT_URLCONF: urlpatterns,
  DATABASES: { default: env.DATABASE_URL ? postgres({ url: env.DATABASE_URL }) : d1('DB') },
}))
```

| Django | Ghuri |
|---|---|
| `from django.conf import settings; settings.DEBUG` | `getSettings().DEBUG` |
| `getattr(settings, 'X', default)` | `setting('X', default)` |
| `os.environ['KEY']` | `env.KEY` in settings, `getEnv().KEY` elsewhere |
| `'django.contrib.auth'` and friends | `ContentTypesConfig`, `AuthConfig`, `SessionsConfig` from `@ghuri/auth` |
| `'rest_framework.authtoken'` | `AuthTokenConfig` from `@ghuri/auth` |
| `'django.contrib.admin'` | `AdminConfig` from `@ghuri/admin` |

## Models

```python title="models.py"
class Post(models.Model):
    title = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    author = models.ForeignKey(User, on_delete=models.CASCADE, related_name='posts')
    tags = models.ManyToManyField(Tag, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['-created_at']

    def __str__(self):
        return self.title
```

```ts title="models.ts"
export class Post extends Model({
  title: new CharField({ maxLength: 200 }),
  slug: new SlugField({ unique: true }),
  author: new ForeignKey(() => User, { onDelete: CASCADE, relatedName: 'posts' }),
  tags: new ManyToManyField(() => Tag, { blank: true }),
  createdAt: new DateTimeField({ autoNowAdd: true }),
}) {
  static Meta = { ordering: ['-createdAt'] }
  toString() { return this.title }
}
```

| Django | Ghuri |
|---|---|
| `models.CASCADE` | `CASCADE` (import from `@ghuri/orm`) |
| `post.author_id` | `post.authorId` |
| `post.author` | `await post.author` |
| `user.post_set.all()` | `await user.postSet.all()` (camelCase; or the `relatedName`) |
| `filter(post__title='x')` (reverse lookup) | `filter({ post__title: 'x' })` |
| `post.save(update_fields=['title'])` | `await post.save({ updateFields: ['title'] })` |
| `post.full_clean()` | `await post.fullClean()` |
| `Post._meta.get_field('title')` | `Post._meta.getField('title')` |
| `class Meta: abstract = True` | `static Meta = { abstract: true }` |
| `objects = PublishedManager()` | `static published = new PublishedManager()` |
| `def get_queryset(self)` (manager) | `getQueryset()` |
| `pk = models.CompositePrimaryKey('product_id', 'order_id')` | `pk: new CompositePrimaryKey('productId', 'orderId')` |
| `models.DateTimeField(db_default=Now())` | `new DateTimeField({ dbDefault: Now() })` |
| `models.GeneratedField(expression=F('a') * F('b'), output_field=models.IntegerField(), db_persist=True)` | `new GeneratedField({ expression: F('a').mul(F('b')), outputField: new IntegerField(), dbPersist: true })` |
| `item.pk == (1, 'A755H')` | `item.pk` is an array: `[1, 'A755H']` |

## Queries

| Django | Ghuri |
|---|---|
| `Post.objects.all()` | `await Post.objects.all()` |
| `Post.objects.filter(published=True)` | `await Post.objects.filter({ published: true })` |
| `.exclude(title__startswith='x')` | `.exclude({ title__startswith: 'x' })` |
| `.order_by('-created_at')` | `.orderBy('-createdAt')` |
| `qs[:10]` | `qs.slice(0, 10)` |
| `qs[10:20]` | `qs.slice(10, 20)` |
| `Post.objects.get(pk=1)` | `await Post.objects.get({ pk: 1 })` |
| `except Post.DoesNotExist:` | `catch (e) { if (e instanceof Post.DoesNotExist) ... }` |
| `get_object_or_404(Post, slug=s)` | `await getObjectOr404(Post.objects, { slug: s })` |
| `qs.first()`, `qs.count()`, `qs.exists()` | `await qs.first()`, `await qs.count()`, `await qs.exists()` |
| `qs.values('id', 'title')` | `await qs.values('id', 'title')` |
| `qs.values_list('id', flat=True)` | `await qs.valuesList('id', { flat: true })` |
| `Post.objects.create(title='x')` | `await Post.objects.create({ title: 'x' })` |
| `obj, created = get_or_create(slug=s, defaults={...})` | `const [obj, created] = await getOrCreate({ slug: s }, { defaults: {...} })` |
| `bulk_create([...])` | `await bulkCreate([...])` |
| `bulk_create(objs, update_conflicts=True, unique_fields=[...], update_fields=[...])` | `await bulkCreate(objs, { updateConflicts: true, uniqueFields: [...], updateFields: [...] })` |
| `qs.update(published=True)` | `await qs.update({ published: true })` |
| `total, per_model = qs.delete()` | `const [total, perModel] = await qs.delete()` |
| `qs.in_bulk([1, 2])` (a `dict`) | `await qs.inBulk([1, 2])` (a `Map`) |
| `Q(a=1) \| Q(b=2)` | `Q({ a: 1 }).or(Q({ b: 2 }))` |
| `Q(a=1) & ~Q(c=3)` | `Q({ a: 1 }).and(Q.not({ c: 3 }))` |
| `F('views') + 1` | `F('views').add(1)` |
| `qs.annotate(n=Count('comments'))` | `qs.annotate({ n: Count('comments') })` |
| `qs.aggregate(Avg('views'))` | `await qs.aggregate({ avg: Avg('views') })` (always named) |
| `select_related('author')` | `selectRelated('author')` |
| `prefetch_related('tags')` | `prefetchRelated('tags')` |
| `qs.fetch_mode(models.FETCH_PEERS)` (Django 6.1) | `qs.fetchMode(FETCH_PEERS)` |
| `for p in qs:` | `for await (const p of qs)` or `for (const p of await qs)` |
| `with transaction.atomic():` | `await atomic(async () => { ... })` (no rollback on D1, see below) |
| `transaction.on_commit(fn)` | `onCommit(fn)` |
| `connection.cursor().execute(sql, params)` | `(await connections.get()).execute(sql, params)` |

## URLs and views

| Django | Ghuri |
|---|---|
| `path('posts/<int:id>/', view, name='detail')` | `path('posts/<int:id>/', view, { name: 'detail' })` |
| `re_path(r'^x/$', view)` | `rePath('^x/$', view)` |
| `include('blog.urls')` | `include(blogUrls)` (an imported module or array) |
| `app_name = 'blog'` | `export const urlpatterns = urlpatterns('blog', [...])` (or `export const appName = 'blog'`) |
| `reverse('blog:detail', kwargs={'id': 1})` | `reverse('blog:detail', { id: 1 })` |
| `def view(request, id):` | `function view(c: Context)` with `kwargs(c).id` |
| `request.GET.get('q')` | `c.req.query('q')` |
| `request.POST` | `await c.req.parseBody()` |
| `json.loads(request.body)` | `await c.req.json()` |
| `request.user` | `getUser(c)` |
| `request.session['k'] = v` | `c.get('session')` (see [Authentication](/docs/topics/authentication/)) |
| `JsonResponse(data)` | `json(c, data)` or `c.json(data)` |
| `redirect('home')` | `redirect(c, 'home')` |
| `render(request, 'x.html', ctx)` | `c.html(<Page {...ctx} />)` with Hono JSX |
| `raise Http404` | `throw new Http404()` |
| `class MyView(View): def get(self, request)` | `class MyView extends View { async get(c) }` |
| `MyView.as_view()` | `MyView.asView()` |
| `@login_required` | `loginRequired(view)` |
| `@permission_required('blog.add_post')` | `permissionRequired('blog.add_post')(view)` |
| `@csrf_exempt` | `csrfExempt(view)` |
| `@xframe_options_exempt` | `xframeOptionsExempt(view)` |
| `request.META['REMOTE_ADDR']` | `getRemoteAddr(c)` |

## Middleware

| Django | Ghuri |
|---|---|
| `def __call__(self, request): response = self.get_response(request)` | `async handle(c, next) { await next(); c.res }` |
| `'django.middleware.security.SecurityMiddleware'` | `SecurityMiddleware` (from `@ghuri/core`) |
| `'django.contrib.sessions.middleware.SessionMiddleware'` | `SessionMiddleware` (from `@ghuri/auth`) |
| `'django.middleware.csrf.CsrfViewMiddleware'` | `CsrfMiddleware` |
| `django-cors-headers` | `CorsMiddleware` + `CORS` setting |

## Admin

| Django | Ghuri |
|---|---|
| `admin.site.register(Post)` | `admin.site.register(Post)` |
| `@admin.register(Post)` | `@admin.register(Post)` |
| `class PostAdmin(admin.ModelAdmin)` | `class PostAdmin extends ModelAdmin<Post>` |
| `list_display = ('title', 'author')` | `listDisplay = ['title', 'author']` |
| `list_filter`, `search_fields` | `listFilter`, `searchFields` |
| `prepopulated_fields = {'slug': ('title',)}` | `prepopulatedFields = { slug: ['title'] }` |
| `inlines = [CommentInline]` | `inlines = [CommentInline]` |
| `class CommentInline(admin.TabularInline): model = Comment` | `class CommentInline extends TabularInline { model = Comment }` |
| `def has_change_permission(self, request, obj=None)` | `async hasChangePermission(c, obj?)` |
| `@admin.action(description='Publish')` | `action({ description: 'Publish' }, async (modelAdmin, c, queryset) => {...})` |
| `@admin.display(description='Title', boolean=True)` | `@display({ description: 'Title', boolean: true })` |
| `self.message_user(request, 'Done')` | `await this.messageUser(c, 'Done')` |

## Django REST framework

| DRF | Ghuri |
|---|---|
| `class PostSerializer(serializers.ModelSerializer)` | `class PostSerializer extends ModelSerializer<Post>` |
| `class Meta: model = Post; fields = [...]` | `static Meta = { model: Post, fields: [...] }` |
| `read_only_fields` | `readOnlyFields` |
| `serializers.CharField(source='author.username', read_only=True)` | `new CharField({ source: 'author.username', readOnly: true })` |
| `def validate_title(self, value)` | `validateTitle(value)` |
| `serializer.is_valid(raise_exception=True)` | `await serializer.isValid({ raiseException: true })` |
| `serializer.data` | `await serializer.getData()` |
| `serializer.validated_data` | `serializer.validatedData` |
| `serializer.save(author=request.user)` | `await serializer.save({ author: this.request.user })` |
| `class PostViewSet(viewsets.ModelViewSet)` | `class PostViewSet extends ModelViewSet<Post>` |
| `queryset`, `serializer_class` | `queryset`, `serializerClass` |
| `permission_classes = [IsAuthenticated]` | `permissionClasses = [IsAuthenticated]` |
| `IsAuthenticated \| IsAdminUser`, `&`, `~` | `IsAuthenticated.or(IsAdminUser)`, `.and(...)`, `.not()` |
| `def get_queryset(self)` | `getQueryset()` |
| `def perform_create(self, serializer)` | `async performCreate(serializer)` |
| `@action(detail=True, methods=['post'])` | `@action({ detail: true, methods: ['post'] })` |
| `def publish(self, request, pk=None)` | `async publish(request, kwargs)` |
| `self.request.data`, `self.request.query_params` | `this.request.data`, `this.request.query` |
| `router = DefaultRouter(); router.register(r'posts', PostViewSet)` | `const router = new DefaultRouter(); router.register('posts', PostViewSet)` |
| `path('api/', include(router.urls))` | `path('api/', include(router.urls))` |
| `@api_view(['GET'])` | `apiView(['GET'])(fn)` |
| `Response(data, status=201)` | `new APIResponse(data, 201)` (or return plain data) |
| `serializer = PostSerializer(posts, many=True)` | `new PostSerializer({ instance: posts, many: true })` |
| `REST_FRAMEWORK = {'PAGE_SIZE': 20}` | `REST_FRAMEWORK: { PAGE_SIZE: 20 }` |
| `drf-spectacular` | `SchemaView`, `SwaggerUIView`, `ScalarView` (built in) |
| `./manage.py generateschema --file openapi.yaml` | `npx ghuri generateschema --file openapi.yaml` (`RestFrameworkConfig` in `INSTALLED_APPS`) |
| `rest_framework.authtoken` | `TokenAuthentication`, `obtainAuthToken` from `@ghuri/auth/rest` |
| `djangorestframework-simplejwt` | `JWTAuthentication`, `TokenObtainPairView` from `@ghuri/auth/rest` |

## GraphQL (graphene-django)

| graphene-django | Ghuri (`@ghuri/graphql`) |
|---|---|
| `class PostType(DjangoObjectType): class Meta: model = Post; fields = (...)` | `class PostType extends ModelType { static Meta = { model: Post, fields: [...] } }` |
| `def resolve_title(self, info)` | `static resolveTitle(post, args, info)` |
| `get_queryset(cls, queryset, info)` | `static getQueryset(qs, info)` |
| `class Query(graphene.ObjectType)` per app, combined by inheritance | `class BlogQuery extends Query` + `new Schema({ query: [BlogQuery, …] })` |
| `relay.Node`, `DjangoFilterConnectionField(PostType)` + `filter_fields` | `interfaces: [Node]`, `ConnectionField(PostType)` + `Meta.filterFields` |
| `allPosts(title_Icontains: "x")` | `allPosts(filter: { title: { icontains: "x" } }, orderBy: ["-createdAt"])` |
| `SerializerMutation` with `serializer_class` | `SerializerMutation` with `serializerClass` (your REST serializer and permission classes) |
| `GraphQLView.as_view(graphiql=True)` | `GraphQLView.asView({ graphiql: true })` |
| `GRAPHENE = {'SCHEMA': 'mysite.schema.schema'}` | `GRAPHQL: { SCHEMA: schema }` |
| `./manage.py graphql_schema` | `npx ghuri graphql_schema` |
| `@login_required` (django-graphql-jwt) | `loginRequired(resolver)` |
| `graphene_file_upload`: `Upload` + `FileUploadGraphQLView` | `Upload` from `@ghuri/graphql`; `GraphQLView` handles the multipart request |

See [GraphQL](/docs/topics/graphql/).

## Channels (WebSockets)

| Django Channels | Ghuri (`@ghuri/realtime`) |
|---|---|
| `class ChatConsumer(AsyncJsonWebsocketConsumer)` | `class ChatConsumer extends JsonWebSocketConsumer` |
| `websocket_urlpatterns` + `URLRouter` in `asgi.py` | `path('ws/chat/<slug:room>/', ChatConsumer.asView())` in `urls.ts` |
| `AuthMiddlewareStack`, `AllowedHostsOriginValidator` | `MIDDLEWARE` runs on the handshake; the Origin check is built in |
| `self.scope['user']`, `self.scope['url_route']['kwargs']` | `this.user`, `this.scope.params` |
| `group_add(group, self.channel_name)` in `connect` | `static room = (scope) => …` (one room per socket) |
| `channel_layer.group_send(group, {'type': 'chat.message', …})` | `channelLayer.groupSend(room, { type: 'chat.message', … })` |
| `async def chat_message(self, event)` | `async chatMessage(event)` |
| `CHANNEL_LAYERS` (Redis) | `REALTIME: { LAYER: durableObjectLayer('REALTIME') }` |
| `WebsocketCommunicator` | `WebSocketCommunicator` from `@ghuri/realtime/testing` |

Consumers are rebuilt for every event (Durable Objects hibernate), so keep per-connection data in
`this.state`, not on `this`. See [WebSockets](/docs/topics/websockets/).

## Auth

| Django | Ghuri |
|---|---|
| `from django.contrib.auth.models import User` | `import { User } from '@ghuri/auth'` |
| `get_user_model()` | `getUserModel()` |
| `User.objects.create_user(username, password=...)` | `await User.objects.createUser({ username, password })` |
| `user.set_password(pw)` / `check_password(pw)` | `await user.setPassword(pw)` / `await user.checkPassword(pw)` |
| `authenticate(request, username=u, password=p)` | `await authenticate(c, { username: u, password: p })` |
| `login(request, user)` / `logout(request)` | `await login(c, user)` / `await logout(c)` |
| `user.has_perm('blog.change_post')` | `await user.hasPerm('blog.change_post')` |
| `class User(AbstractUser)` | `Model({...}, { extends: AbstractUser })` + `AUTH_USER_MODEL` |

Password hashes use Django's `pbkdf2_sha256$<iterations>$<salt>$<hash>` format, so a user table
copied from Django keeps working.

## Social login (django-allauth)

| django-allauth | Ghuri (`@ghuri/socialauth`) |
|---|---|
| `allauth.socialaccount` + a provider app per provider | `SocialAuthConfig` (providers built in) |
| `SOCIALACCOUNT_PROVIDERS = {'github': {'APP': {...}}}` | `SOCIALACCOUNT: { PROVIDERS: { github: { APP: { clientId, secret } } } }` |
| `path('accounts/', include('allauth.urls'))` | `path('accounts/', include(socialUrls))` |
| `{% provider_login_url 'github' %}` | `reverse('socialaccount_login', { provider: 'github' })` (POST) |
| `SOCIALACCOUNT_AUTO_SIGNUP`, `…_EMAIL_AUTHENTICATION`, `…_STORE_TOKENS` | `AUTO_SIGNUP`, `EMAIL_AUTHENTICATION`, `STORE_TOKENS` |
| `DefaultSocialAccountAdapter` | `SocialAccountAdapter` |

See [Social login](/docs/topics/social-login/). For custom flows (your own IdP, magic links, API keys) see
[Login strategies](/docs/topics/login-strategies/).

## OAuth provider (django-oauth-toolkit)

| django-oauth-toolkit | Ghuri (`@ghuri/oauth-provider`) |
|---|---|
| `'oauth2_provider'` in `INSTALLED_APPS` | `OAuth2ProviderConfig` (app label `oauth2_provider`, tables `oauth2_provider_*`) |
| `path('o/', include('oauth2_provider.urls'))` | `path('oauth/', include(oauth2ProviderUrls))` plus `oauth2WellKnownUrls` at the root |
| `OAUTH2_PROVIDER = {'SCOPES': {...}, 'ACCESS_TOKEN_EXPIRE_SECONDS': ...}` | `OAUTH2_PROVIDER: { SCOPES: {...}, ACCESS_TOKEN_EXPIRE_SECONDS: ... }` |
| `Application`, `RefreshToken`, `skip_authorization` | `Application`, `RefreshToken`, `skipAuthorization` |
| `OAuth2Authentication`, `TokenHasScope`, `required_scopes` | `OAuth2Authentication`, `TokenHasScope`, `requiredScopes` (`@ghuri/oauth-provider/rest`) |
| `manage.py cleartokens` | `ghuri cleartokens` |

See [MCP server with OAuth](/docs/topics/mcp-oauth/).

## Email

| Django | Ghuri (`@ghuri/mail`) |
|---|---|
| `send_mail(subject, message, from_email, recipient_list, html_message=…)` | `await sendMail(subject, message, fromEmail, recipientList, { htmlMessage })` |
| `send_mass_mail(datatuple)`, `mail_admins()`, `mail_managers()` | `await sendMassMail(tuples)`, `await mailAdmins()`, `await mailManagers()` |
| `EmailMessage(subject, body, from_email, to, bcc, …)` | `new EmailMessage(subject, body, { fromEmail, to, bcc, … })` |
| `EmailMultiAlternatives` + `attach_alternative(html, 'text/html')` | `EmailMultiAlternatives` + `attachAlternative(html, 'text/html')` |
| `get_connection()` | `getConnection()` |
| `EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'` | `EMAIL_BACKEND: smtpBackend()` from `@ghuri/mail/smtp` (Node only) |
| console / locmem / dummy backends | `consoleBackend()`, `locmemBackend()`, `dummyBackend()` |
| `mail.outbox` in tests | `outbox` from `@ghuri/mail/testing` (with `useOutbox()`) |

On Workers, use `cloudflareEmailBackend()` or `resendBackend({ apiKey })`. There is no default
SMTP backend. See [Sending email](/docs/topics/email/).

## Multi-tenancy

Django has no built-in multi-tenancy. `@ghuri/tenants` uses one shared schema with a tenant
foreign key on every row, like `django-multitenant` or `django-scopes`, rather than
`django-tenants`' schema per tenant, which D1 and SQLite cannot do.

| Django add-ons | Ghuri (`@ghuri/tenants`) |
|---|---|
| `TenantModel` / a `tenant` FK on each model | `tenantModel({ field: 'store', to: () => Store })` as the model factory |
| `TenantMainMiddleware` (by domain) | `TenantMiddleware` + `TENANTS.RESOLVERS` (`HostResolver`, `SubdomainResolver`, `HeaderResolver`) |
| `with scope(store=s):` (django-scopes) | `await runAsTenant(s, async () => { … })` |
| `with scopes_disabled():` | `withoutTenant(() => …)` or `Model.unscoped` |
| `connection.set_tenant(t)` (django-tenants) | `activateTenant(t)` |
| `ScopeError` when no scope is active | `TenantNotSet`: queries fail closed |

See [Multi-tenancy](/docs/topics/multi-tenancy/).

## Signals, cache, commands

| Django | Ghuri |
|---|---|
| `@receiver(post_save, sender=Post)` | `receiver(postSave, { sender: Post })(fn)` |
| `post_save.connect(fn, sender=Post)` | `postSave.connect(fn, { sender: Post })` |
| `def fn(sender, instance, created, **kwargs)` | `async ({ sender, instance, created }) => {}` |
| `from django.core.cache import cache` | `import { cache } from '@ghuri/core'` |
| `cache.set('k', v, 300)` | `await cache.set('k', v, 300)` |
| `cache.get_or_set('k', fn, 300)` | `await cache.getOrSet('k', fn, 300)` |
| `class Command(BaseCommand): def handle(self, *args, **options)` | `class Command extends BaseCommand { async handle(args, io) }` |
| `def add_arguments(self, parser): parser.add_argument('--dry-run')` | `addArguments(parser) { parser.option('--dry-run') }` |
| `self.stdout.write(self.style.SUCCESS('ok'))` | `io.stdout(io.style.success('ok'))` |
| `raise CommandError('...')` | `throw new CommandError('...')` |
| cron job running a command | `onSchedule('0 3 * * *', fn)` + `triggers.crons` in `wrangler.jsonc` |
| Celery task consumer | `onQueue('emails', fn)` + a Cloudflare Queues consumer binding |
| `@task(queue_name='emails')` (Django 6.0 `django.tasks`) | `task(fn, { queueName: 'emails' })` from `@ghuri/tasks` |
| `my_task.enqueue(post.pk)` / `aenqueue` | `await myTask.enqueue(post.pk)` |
| `TASKS = {"default": {"BACKEND": "...ImmediateBackend"}}` | `TASKS: { default: immediate() }` (or `cloudflareQueues()`, `database()`, `dummy()`) |
| django-tasks `db_worker` | `npx ghuri db_worker` |
| Celery beat | `periodicTask('0 3 * * *', task)` from `@ghuri/tasks` |

## Differences and limitations

These are the places where Ghuri behaves differently from Django on purpose, or has not caught
up yet.

:::note[Tasks]
`@ghuri/tasks` follows Django 6.0's `django.tasks`. Tasks are named `<app label>.<export name>`
(`modulePath`) because there are no module paths at runtime; arguments are positional only;
`returnValue` throws `TaskResultNotReady` instead of `ValueError`; `TaskError` has
`exceptionClassPath` and `traceback`. Ghuri adds retries (`maxAttempts`, `retryDelay`), periodic
tasks, request context carried to the worker, and `DummyBackend.runPending()`. See
[Tasks](/docs/topics/tasks/).
:::

:::caution[D1 transactions do not roll back]
D1 has no interactive transactions. On D1, `atomic()` runs the callback directly: there is no
isolation and **no rollback** if it throws (`onCommit` callbacks still run after it succeeds).
For all-or-nothing writes on D1 use `(await connections.get()).batch([...])`. On SQLite and
Postgres, `atomic()` is a real transaction with savepoints for nested blocks. See
[Transactions](/docs/topics/transactions/).
:::

:::note[Migrations]
`makemigrations` (including `--empty`, `--merge`, `--check`), `migrate` (including `--fake`,
`--fake-initial`, `--plan`), `showmigrations`, `sqlmigrate` and `--database <alias>` all work.
**`squashmigrations` and `inspectdb` do not exist yet**, and neither do changes to a model's
primary key / auto field. Data migrations use
`ops.RunCode(async (apps, conn, { using }) => {...})` instead of `RunPython`. Swappable models:
`to=settings.AUTH_USER_MODEL` is `to: swappableModel('AUTH_USER_MODEL', 'auth.User')` and
`swappable_dependency()` is `swappableDependency()`; it depends on the migration that creates the
model rather than always `__first__`. A swapped model is not returned by `apps.getModel()`, and
`Meta.swappable` may name a nested setting (`'AGENTS.CONVERSATION_MODEL'`).
:::

:::note[Admin]
No green "+" related-object popups, no `jsi18n`, no "show facets", no `@` full-text search
(treated as `icontains`). Templates are JSX components rather than overridable template files:
replace them with an admin theme (`AdminSite.theme` or `setAdminTheme()`, the equivalent of
overriding `admin/*.html`), or customise through `ModelAdmin` options, hooks, CSS and custom
views. See the [admin reference](/docs/topics/admin-reference/#themes).
:::

:::note[MCP]
The MCP server in `@ghuri/agents` authenticates with your REST authentication classes (for
example `Authorization: Token <key>`), or, in OAuth mode, with access tokens from
`@ghuri/oauth-provider`. See [AI agents and MCP](/docs/topics/agents-mcp/) and
[MCP server with OAuth](/docs/topics/mcp-oauth/).
:::

:::note[OAuth provider]
`@ghuri/oauth-provider` follows django-oauth-toolkit's names and tables, with these differences:

- **`Grant` means something else.** In django-oauth-toolkit, `Grant` is the authorization code. Here
  `AuthorizationCode` is the code, and `Grant` is the user's consent for a client (scopes,
  resource and app-defined `props`). Every refresh token belongs to a grant, and revoking the grant
  ends all of them.
- **Access tokens are not stored.** They are signed JWTs (RFC 9068) bound to a resource
  (`aud`), so there is no `AccessToken` model. Codes, refresh tokens and client secrets are
  stored as SHA-256 hashes.
- **OAuth 2.1 only.** The authorization code grant always requires PKCE `S256`, and refresh tokens
  always rotate, with reuse detection. There are no implicit, password, client-credentials or
  OpenID Connect flows.
- **Clients can register themselves**, through Client ID Metadata Documents and RFC 7591 dynamic
  registration, as MCP clients need.
:::

Other differences:

- **Reverse accessors are camelCase**: `user.postSet`, not `user.post_set`. The lookup name is
  `post`.
- **Token login is throttled**: `obtainAuthToken` follows `DEFAULT_THROTTLE_CLASSES`, where DRF's
  `ObtainAuthToken` sets `throttle_classes = ()`. Use `asView({ throttleClasses: [] })` for DRF's behaviour.
- **Users do not print their password hash**: `console.log(user)` shows `password: '<hidden>'`, and
  `user.toJSON()` leaves it out. `user.password` is unchanged.
- **`inBulk()` returns a `Map`** and **`delete()` returns `[total, perModel]`**.
- **Text longer than its column fails on SQLite and D1 too**: saving more characters than a `CharField`'s
  `maxLength` raises `DataError` on every database, as Postgres does. Django leaves SQLite to store it.
- **List serializers can load the relations they read** (opt-in): with `REST_FRAMEWORK.AUTO_PREFETCH_RELATED: true`,
  a `ListSerializer` prefetches every relation its child serializer reads (nested serializers,
  `source: 'author.name'`, many-related fields) before rendering a list of model instances, one query per relation
  instead of one per item. Off by default, as in DRF, which leaves that to `select_related()` /
  `prefetch_related()` in the view.
- **A repeated query is reported in `DEBUG`**: when one request runs the same `SELECT` five times or more, Ghuri
  logs a warning naming it (`REPEATED_QUERY_WARNING` sets the threshold, `false` turns it off). Django leaves this
  to django-debug-toolbar.
- **Fetch modes cover foreign keys and one-to-one relations**: `FETCH_PEERS` and `FETCH_RAISE` act on forward
  foreign keys and both sides of one-to-one fields, as in Django 6.1. Deferred fields are not loaded on access in
  Ghuri (reading one returns `undefined`), so fetch modes do not apply to them.
- **64-bit integers** are JavaScript numbers by default, and a value beyond 2<sup>53</sup> raises `DataError`
  instead of being rounded. Set [`mode: 'bigint'` or `'string'`](/docs/reference/fields/#64-bit-integers) for
  Python's exact behaviour.
- **Decimals with more than 15 significant digits** raise `DataError` when saved on SQLite and D1, where Django
  stores a rounded value.
- **Composite primary keys** are arrays (`[1, 'A755H']`) rather than tuples, and the errors
  Django raises as `ValueError` (a `pk` lookup value of the wrong shape, `Max('pk')`) are
  `TypeError`s. A `CompositePrimaryKey` not named `pk` fails when the model is defined
  (`ImproperlyConfigured`) instead of at `check` time. `inBulk()` doesn't accept them (a `Map`
  can't be keyed by an array), `dumpdata` writes the pk as a JSON list, and `ForeignObject` does not
  exist, so relations to a composite-key model aren't possible yet. See
  [Composite primary keys](/docs/topics/composite-primary-keys/).
- **Database defaults and generated fields** follow Django 5.0 (`DatabaseDefault` on new instances,
  values read back after an insert), with these differences: `RawSQL` and `Func` are classes
  (`new RawSQL('gen_random_uuid()')`), and migration files import the expressions they use from
  `@ghuri/orm/migrations`. `save()` also reads a `GeneratedField` back after an update (`UPDATE …
  RETURNING`), where Django needs `refresh_from_db()`. Errors Django raises as `ValueError` or reports as
  system checks (`dbPersist` missing, a `dbDefault` that refers to a column, a non-persisted generated
  field on Postgres) are thrown when the field is defined or when its column is created. See
  [Database defaults and generated fields](/docs/topics/models/#database-defaults-and-generated-fields).
- **Upserts go further than `update_conflicts`.** `bulkCreate({ updateConflicts })` follows
  Django 4.1 (its option errors are `TypeError`s and `FieldError`s rather than `ValueError`s), but
  `updateFields` may also be an object of expressions, and `Model.objects.upsert(row, { conflict,
  update, where, returning })` has no Django counterpart: `F('n').add(Excluded('n'))` increments the
  existing row, `where` can skip the update (an idempotent write), and the stored row comes back
  through `RETURNING`, all in one statement. In Django this needs raw SQL. With `updateConflicts`,
  an instance that already had a primary key (a default UUID) gets the key of the row it updated;
  Django keeps the instance's own, which matches no row. See
  [Inserting or updating in one statement](/docs/topics/queries/#inserting-or-updating-in-one-statement).
- **Serializers are async**: `await serializer.isValid()`, `await serializer.getData()`.
- **Throttles do not trust `X-Forwarded-For` by default.** DRF uses the whole header when
  `NUM_PROXIES` is `None`; Ghuri ignores it unless `NUM_PROXIES` is set and identifies clients by
  `CF-Connecting-IP` on Cloudflare or the socket address on Node. See
  [throttling](/docs/topics/rest/throttling/#client-ip-addresses).
- **Table names follow Django** (`auth_user`, `django_session`, `django_admin_log`), and
  password hashes and signed cookies are byte-compatible, so an existing Django database can be
  shared or migrated.

## Things that do not exist (yet)

- **Template language.** Use Hono JSX (`.tsx` views) or a frontend framework talking to the API.
- **Forms.** The admin and serializers cover validation; a standalone `@ghuri/forms` is on the
  roadmap.
- **Multi-table inheritance and proxy models.** Use abstract models and composition.
- **Database routers.** Multiple aliases in `DATABASES` work with `using()` and
  `--database <alias>`, but automatic routing is on the roadmap.
- **`squashmigrations`, `inspectdb`.**
- **Sync ORM calls.** Every database operation is `async`, everywhere.
- **i18n**, GIS, `contenttypes` generic relations beyond what auth needs.
