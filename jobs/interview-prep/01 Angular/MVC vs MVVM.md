---
title: MVC vs MVVM
tags: [angular, dotnet, architecture, interview]
aliases: [MVC, MVVM, Model View Controller, Model View ViewModel]
---
# MVC vs MVVM

> [!abstract] Definition (brief)
> **MVC** splits an app into Model (data and rules), View (UI) and Controller (receives input, picks the model and view). **MVVM** replaces the controller with a **ViewModel**: an object that exposes state and commands, and the View **binds** to it declaratively so UI and state stay in sync without manual wiring.

## Side by side

| | MVC | MVVM |
|---|---|---|
| Input handled by | Controller | View binds to ViewModel commands |
| View ↔ logic link | Controller picks the view and passes a model | Data binding (one- or two-way) |
| View knows about | The model (often) | Only the ViewModel's shape |
| Testing | Controller actions | ViewModel (no UI needed) |
| Typical stacks | ASP.NET Core MVC, Rails, Spring MVC | WPF, Angular, Vue, Knockout |

## Where Angular fits
Angular is component-based and closest to **MVVM**:
- **Model**: interfaces, API DTOs, domain services.
- **View**: the component template (`.html`).
- **ViewModel**: the component class; it exposes signals or observables the template binds to, and methods the template calls.

```ts
@Component({
  selector: 'app-transfer',
  imports: [FormsModule],
  template: `
    <input [(ngModel)]="amount" />                       <!-- two-way binding -->
    <button (click)="submit()" [disabled]="!canSubmit()">Send</button>
    <p>{{ message() }}</p>
  `,
})
export class TransferComponent {                           // ← ViewModel
  private api = inject(WalletApi);                         // ← talks to the Model layer
  amount = signal(0);
  message = signal('');
  canSubmit = computed(() => this.amount() > 0);
  submit() { this.api.transfer(this.amount()).subscribe(r => this.message.set(r.status)); }
}
```
AngularJS (1.x) was often described as MVC / "MVW" (whatever works). Modern Angular is better explained as components + services + data binding.

## MVC in ASP.NET Core

```csharp
public class WalletController : Controller                     // Controller
{
    private readonly IWalletService _svc;
    public WalletController(IWalletService svc) => _svc = svc;

    public async Task<IActionResult> Details(int id)
    {
        var wallet = await _svc.GetAsync(id);                  // Model
        return View(new WalletViewModel(wallet));              // View + view model
    }
}
```
Here "ViewModel" just means a shaped DTO for the view. It is not MVVM's binding object.

## Razor Pages = page-focused MVC (the PageModel)

```csharp
public class DetailsModel : PageModel                        // behaves like a controller + view model for one page
{
    private readonly IWalletService _svc;
    public DetailsModel(IWalletService svc) => _svc = svc;

    public WalletDto Wallet { get; private set; } = default!;
    public async Task OnGetAsync(int id) => Wallet = await _svc.GetAsync(id);
}
```
See [[PageModel and SSR]].

## Interview Q&A

> [!question]- Is Angular MVC or MVVM?
> Neither strictly. Components with templates bound to class state are closest to MVVM: the template is the View, the class is the ViewModel, services and DTOs are the Model.

> [!question]- Main advantage of MVVM?
> Testable presentation logic without the UI, and less glue code because binding keeps View and state in sync.

> [!question]- Main advantage of MVC?
> Clear request handling: the controller decides the response and view. It fits server-rendered request/response apps well.

> [!question]- How is a Razor Page different from an MVC action?
> A Razor Page groups handler and view together per page (`OnGet`, `OnPost`), while MVC splits controller actions and views by resource. Razor Pages avoid large controllers for page-oriented apps.

> [!tip] Your experience
> You have shipped both styles: server-rendered ASP.NET (Razor Pages on .NET 6 at TNW, .NET Framework at NAF) and component-based front ends (Angular, React). That is a good "I've seen both" answer.

Related: [[PageModel and SSR]] · [[Clean Architecture]] · [[Angular 18 to 19]]
