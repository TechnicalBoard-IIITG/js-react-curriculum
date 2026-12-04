# 7. Revision

## Summary

Paths determine the active route branch. Place an Outlet where children belong. Validate route params against real data and keep bookmarkable filters in search params. Verify direct entry and reload against your deployment's HTML fallback.

## Syntax reference

| Intent | Syntax |
| --- | --- |
| Route target | `<Route path="about" element={<About />} />` |
| Shared component slot | `<Outlet />` |
| Current route values | `const { id } = useParams()` |
| Read URL query | `const [params, set] = useSearchParams()` |
| Navigate after action | `navigate("/done", { replace: true })` |

## Glossary

- **Route branch.** The matching parent and child route declarations.
- **Index route.** A child shown at the exact parent location.
- **Path parameter.** A named segment captured from the URL.
- **Search parameter.** A named value from the query string.
- **HTML fallback.** Host routing that serves the app shell for direct application paths.

## Mistakes checklist

- Use Link or NavLink for ordinary internal navigation.
- Check Outlet whenever nested content is missing.
- Resolve parameter types explicitly.
- Use URLSearchParams for encoding.
- Reload a deep route on the actual host.

## Self-assessment

1. How does an index route differ from a wildcard?
2. Which filter state belongs in a URL?
3. What changes if a submission uses replace?

## Completion checklist

- [ ] I ran each worked example and can explain its trace.
- [ ] I completed Sets A to E and recorded how I checked each exercise.
- [ ] My three core projects meet their listed acceptance criteria.
- [ ] I reproduced and repaired at least three mistakes from this sheet.

## Official documentation

- [React Router 7 installation](https://reactrouter.com/7.18.7/start/declarative/installation)
- [React Router 7 routing](https://reactrouter.com/7.18.7/start/declarative/routing)
- [React Router 7 navigation](https://reactrouter.com/7.18.7/start/declarative/navigating)
- [React Router 7 URL values](https://reactrouter.com/7.18.7/start/declarative/url-values)
