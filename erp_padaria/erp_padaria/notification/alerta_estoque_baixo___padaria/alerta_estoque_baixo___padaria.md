
<div style="padding: 20px; font-family: 'Segoe UI', Arial, sans-serif; max-width: 600px; margin: 0 auto; border: 2px solid #dc3545; border-radius: 8px;">
    <!-- Cabeçalho Vermelho -->
    <div style="background-color: #dc3545; padding: 20px; border-radius: 8px 8px 0 0; text-align: center;">
        <h2 style="color: white; margin: 0; font-size: 24px;">⚠️ ATENÇÃO: ESTOQUE BAIXO</h2>
    </div>
    
    <!-- Corpo do Email -->
    <div style="padding: 25px; background-color: #ffffff;">
        <p style="font-size: 16px; color: #333; margin-top: 0;">O item abaixo foi movimentado e está com estoque baixo:</p>
        
        <table style="width: 100%; border-collapse: collapse; margin: 20px 0; background-color: #f8f9fa;">
            <tr>
                <td style="padding: 12px; border: 1px solid #dee2e6; width: 40%; font-weight: bold; background-color: #e9ecef;">Código do Item:</td>
                <td style="padding: 12px; border: 1px solid #dee2e6; background-color: white;">{{ doc.item_code }}</td>
            </tr>
            <tr>
                <td style="padding: 12px; border: 1px solid #dee2e6; font-weight: bold; background-color: #e9ecef;">Quantidade Movimentada:</td>
                <td style="padding: 12px; border: 1px solid #dee2e6; background-color: white; color: #dc3545; font-weight: bold;">{{ doc.actual_qty }}</td>
            </tr>
            <tr>
                <td style="padding: 12px; border: 1px solid #dee2e6; font-weight: bold; background-color: #e9ecef;">Armazém:</td>
                <td style="padding: 12px; border: 1px solid #dee2e6; background-color: white;">{{ doc.warehouse }}</td>
            </tr>
            <tr>
                <td style="padding: 12px; border: 1px solid #dee2e6; font-weight: bold; background-color: #e9ecef;">Tipo de Movimento:</td>
                <td style="padding: 12px; border: 1px solid #dee2e6; background-color: white;">{{ doc.voucher_type }}</td>
            </tr>
            <tr>
                <td style="padding: 12px; border: 1px solid #dee2e6; font-weight: bold; background-color: #e9ecef;">Data/Hora:</td>
                <td style="padding: 12px; border: 1px solid #dee2e6; background-color: white;">{{ doc.posting_date }} {{ doc.posting_time }}</td>
            </tr>
        </table>
        
        <!-- Rodapé -->
        <div style="margin-top: 30px; padding-top: 20px; border-top: 1px solid #dee2e6; text-align: center; color: #6c757d; font-size: 12px;">
            <p>Este é um alerta automático do sistema ERPNext</p>
            <p>Para configurar os níveis de estoque, acesse: Itens > Reorder Levels</p>
        </div>
    </div>
</div>
